# 修复本地日期边界中的 DST 午夜问题

**日期**: 2026-12-01

1History 原本假设每个本地日都恰好有 24 小时，并直接对本地午夜调用 `unwrap()`。这个假设在夏令时切换日不成立：有些时区的午夜会出现两次，有些时区会跳过午夜，极端情况下甚至会跳过整整一天。

这次修改围绕 issue [#35](https://github.com/localfirstapp/1History/issues/35) 和 PR [#36](https://github.com/localfirstapp/1History/pull/36) 展开。重点不只是消除 panic，还要保证详情页、搜索页、统计、备份和导出的时间范围仍然对应正确的本地日期。

## 1. Rust `chrono` 中的日期和本地时间

理解这个问题，先要区分“日历上的时间”和“时间线上的时间”。

### 1.1 `NaiveDate` 不带时区

`chrono::NaiveDate` 表示一个日历日期，例如 `2026-12-01`。它只包含年、月、日，不包含：

- 时、分、秒；
- 时区；
- UTC 偏移；
- 对应的 Unix 时间戳。

因此，`NaiveDate` 适合表示“用户选择的哪一天”，但不能直接拿来查询 Unix 时间戳范围。代码中的：

```rust
let date = NaiveDate::parse_from_str("2026-12-01", "%Y-%m-%d")?;
```

只完成了字符串到日历日期的解析。要得到这一天在当前机器本地时区的起点，还需要把它和 `00:00:00` 组合成一个 `NaiveDateTime`：

```rust
let local_midnight = date.and_hms_opt(0, 0, 0)?;
```

这里的 `local_midnight` 仍然没有时区，也还不是一个确定的时间线瞬间。它只是“墙上时钟显示为这一天的 00:00:00”。

### 1.2 `Local.from_local_datetime` 为什么不直接返回一个时间

`Local` 是 `chrono` 中代表当前系统本地时区的 `TimeZone`。调用：

```rust
Local.from_local_datetime(&local_midnight)
```

相当于询问：**这个不带时区的本地日期时间，在当前本地时区对应哪个实际瞬间？**

正常情况下会返回一个带时区的 `DateTime<Local>`。但在 DST 切换附近，这个对应关系不一定是唯一的，所以 `chrono` 返回 `LocalResult<DateTime<Local>>`，而不是直接返回 `DateTime<Local>`：

```rust
pub enum LocalResult<T> {
    Single(T),
    Ambiguous(T, T),
    None,
}
```

三种结果分别表示：

- `Single(dt)`：本地时间只对应一个实际瞬间；
- `Ambiguous(earliest, latest)`：本地时间出现两次，例如回拨时钟后，两个不同的 UTC 瞬间都显示为同一个本地时间；
- `None`：本地时间根本不存在，例如时钟向前跳过了这一段时间。

得到 `DateTime<Local>` 后，才能调用 `timestamp_millis()` 把它转换成 Unix 时间戳毫秒，供 SQLite 查询使用：

```rust
match Local.from_local_datetime(&local_midnight) {
    LocalResult::Single(dt) => Ok(dt.timestamp_millis()),
    LocalResult::Ambiguous(earliest, _latest) => Ok(earliest.timestamp_millis()),
    LocalResult::None => {
        // 这个本地时间不存在，需要向后寻找有效时间。
        todo!()
    }
}
```

所以，问题不在 `NaiveDate` 本身。`NaiveDate` 正确地表达了一个不带时区的日历日期；真正需要处理的是：把这个日期的本地午夜映射到实际时间线时，DST 可能让映射变成一对多或无结果。

## 2. 原始问题

旧实现大致如下：

```rust
let dt = Local
    .from_local_datetime(&date.and_hms_opt(0, 0, 0).unwrap())
    .unwrap();
```

`chrono::TimeZone::from_local_datetime` 返回的是 `LocalResult`：

- `Single`：本地时间唯一，对普通日期有效；
- `Ambiguous`：回拨时钟导致同一个本地时间对应两个 UTC 时刻；
- `None`：本地时间不存在，通常由跳时造成。

因此，`unwrap()` 会让请求线程直接 panic。实际报告中的例子是 Hebron 时区在午夜发生回拨，导致同一个日期的 `00:00:00` 同时对应两个瞬间。

## 3. 第一个修法为什么还不够

PR #36 的初始修法确实处理了三种 `LocalResult`，但仍有几个问题。

### 3.1 PR #36 的修法

PR #36 的核心改动是把 `unwrap()` 替换成对三种 `LocalResult` 的显式处理：

```rust
let mut naive = date.and_hms_opt(0, 0, 0).unwrap();

let dt = loop {
    match Local.from_local_datetime(&naive) {
        LocalResult::Single(dt) => break dt,
        LocalResult::Ambiguous(earliest, _latest) => break earliest,
        LocalResult::None => {
            naive += chrono::Duration::minutes(1);
        }
    }
};
```

这个选择解决了原始的两个直接问题：

- `Ambiguous` 使用较早的瞬间，避免再次 panic；
- `None` 向后寻找当天第一个有效的本地时间，适配午夜发生跳时的时区。

随后 PR 又为逐分钟搜索增加了 48 小时上限，并把相同逻辑用于 `tomorrow_midnight`。严格按这里列出的场景，24 小时（包含边界）已经足够：普通 DST 缺口通常只有几分钟到一小时，整天跳过则最多推进到下一天的同一时刻。实现使用 48 小时，是在没有把所有时区历史规则硬编码进程序的前提下留出的保守余量。

不过，24 小时或 48 小时都不是“这一天有这么长”，也不是用来定义查询范围的业务规则。它只限制“从一个不存在的本地午夜向后寻找第一个有效本地时间”的搜索过程。真正的日期范围仍然必须用下一个本地日历边界计算。

### 3.2 无界循环

遇到 `LocalResult::None` 时逐分钟向后搜索。如果某个时区跳过了整天，例如 Samoa 在 2011 年跳过了 12 月 30 日，搜索会跨入下一天；没有边界时，理论上还可能一直运行或发生时间溢出。

### 3.3 `tomorrow_midnight` 仍然使用固定 24 小时

即使 `ymd_midnight` 已经支持 DST，下面这种写法仍然不正确：

```rust
ymd_midnight(ymd) + 24 * 60 * 60 * 1000
```

夏令时切换日可能只有 23 小时或 25 小时。固定加 24 小时会把范围终点推早或推晚一小时。

### 3.4 整天跳过时返回下一天边界

如果被跳过的日期直接返回下一天午夜，而调用方仍把结果标记为原日期，就会把下一天的数据错误地归入被跳过的日期。

单独处理 `LocalResult` 仍然不够：调用方如果继续把一个本地日期加上固定的 24 小时，DST 日的查询终点依旧会错误。因此最终修复把“日期起点”和“下一日期起点”作为一对边界统一计算。

## 4. 正确的边界模型

修复后的原则是：**时间范围按本地日历日期计算，而不是按固定毫秒数计算。**

### 4.1 统一解析本地日期起点

源码中由 `local_start_of_date_ms` 负责解析单个 `NaiveDate`。它从本地 `00:00:00` 开始，最多向后搜索 48 小时：

- `Single`：使用唯一的本地时刻；
- `Ambiguous`：选择较早的 UTC 时刻，保证边界稳定；
- `None`：继续搜索下一个分钟；
- 超过搜索范围或发生日期溢出：返回错误，而不是静默伪造 UTC 时间。

核心实现如下：

```rust
fn local_start_of_date_ms(date: NaiveDate) -> Result<i64> {
    let start = date
        .and_hms_opt(0, 0, 0)
        .context("invalid local date midnight")?;

    for minute in 0..=48 * 60 {
        let candidate = start
            .checked_add_signed(Duration::minutes(minute))
            .context("local date range overflow")?;

        match Local.from_local_datetime(&candidate) {
            LocalResult::Single(dt) => return Ok(dt.timestamp_millis()),
            LocalResult::Ambiguous(earliest, _latest) => {
                return Ok(earliest.timestamp_millis());
            }
            LocalResult::None => continue,
        }
    }

    bail!("could not resolve a local time within 48 hours")
}
```

48 小时足以覆盖已知的 DST 缺口和整天跳过场景，同时避免无界循环。

### 4.2 用下一个本地午夜作为结束边界

在这个基础上，几个公开函数各自承担明确的边界语义：

- `ymd_midnight("2026-12-01")`：解析指定日期的本地起点；
- `ymd_next_midnight("2026-12-01")`：解析指定日期下一天的本地起点；
- `today_midnight()`：解析今天的本地起点，用于今日统计；
- `tomorrow_midnight()`：解析明天的本地起点，用于默认查询结束边界；
- `midnight_days_before_tomorrow(30)`：从明天的本地起点向前数 30 个日历日，用于默认搜索开始边界。

`ymd_next_midnight` 的实现不是给 `ymd_midnight` 加 24 小时，而是先推进 `NaiveDate`，再重新解析本地时间：

```rust
pub fn ymd_next_midnight(ymd: &str) -> Result<i64> {
    let date = NaiveDate::parse_from_str(ymd, r"%Y-%m-%d")
        .with_context(|| format!("Invalid format: {ymd}"))?;
    let next = date.succ_opt().context("date range overflow")?;
    local_start_of_date_ms(next)
}
```

今天和明天的边界，以及按日历天回退的边界，也复用同一个底层实现：

```rust
pub fn today_midnight() -> Result<i64> {
    local_start_of_date_ms(Local::now().date_naive())
}

pub fn tomorrow_midnight() -> Result<i64> {
    midnight_days_before_tomorrow(0)
}

pub fn midnight_days_before_tomorrow(days: i64) -> Result<i64> {
    let tomorrow = Local::now()
        .date_naive()
        .succ_opt()
        .context("date range overflow")?;
    let date = tomorrow
        .checked_sub_signed(Duration::days(days))
        .context("date range overflow")?;
    local_start_of_date_ms(date)
}
```

因此，某日的查询范围现在是：

```text
[本日午夜, 下一日午夜 - 1 毫秒]
```

这样即使本日长度是 23 小时、24 小时或 25 小时，范围仍然准确。对于被整天跳过的日期，起点和终点会落在同一个有效边界，查询结果为空，不会错误包含下一天。

调用方的用法也保持统一：

```rust
let start = ymd_midnight(&ymd)?;
let end = ymd_next_midnight(&ymd)? - 1;
db.select_visits(start, end, keyword)?;
```

首页和搜索页的默认范围则使用：

```rust
let start = midnight_days_before_tomorrow(30)?;
let end = tomorrow_midnight()? - 1;
```

这里的 `- 1` 是因为数据库查询使用闭区间；它把“下一天的起点”转换成“当前范围最后一毫秒”，不会把下一天午夜本身包含进来。

### 4.3 按日历天计算默认范围

首页和搜索页默认显示最近 30 天。旧实现使用 `30 * 24` 小时，这在跨 DST 时会偏移。现在从“明天的本地午夜”向前减去 30 个日历日，再重新解析本地午夜。

## 5. 受影响的调用点

这次修复同步更新了所有日期范围调用：

- `src/util.rs`
  - 统一处理 `LocalResult`；
  - 增加当前午夜、明天午夜、下一日期午夜和日历天偏移工具；
  - 让 `full_timerange` 显式返回错误。
- `src/web.rs`
  - 详情页使用下一本地午夜作为结束边界；
  - 首页和搜索页不再加固定 24 小时；
  - 默认 30 天范围改为日历天计算。
- `src/database.rs`
  - 今日统计使用今日午夜到明日午夜；
  - 不再通过 `明日午夜 - 24 小时` 推导今日开始。
- `src/backup.rs` 和 `src/export.rs`
  - 正确传播全量时间范围解析错误。

## 6. 验证

已通过以下检查：

```text
cargo test
cargo fmt -- --check
cargo clippy --all-targets --all-features -- -D warnings
```

这次问题的核心教训是：**本地日期不是固定长度的时间间隔。** 只要业务语义是“某一天”，就应该先计算下一个本地日历边界，再用两个边界构造查询范围，不能用固定的 24 小时替代。
