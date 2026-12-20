# WorkManage 拡張機能 開発ガイド

`WorkManage.Contracts` を参照して WorkManage の拡張機能（外部 exe）を開発するための手引きです。

---

## 1. 拡張機能の仕組み（概要）

WorkManage は特定のタイミング（イベント）で、登録された**外部実行ファイル(exe)** を呼び出します。

```
[WorkManage 本体] --(イベント発火)--> あなたの拡張exe を起動
   ・引数 -d <入力JSON> を渡す
   ・拡張exe は 標準出力(stdout) に <出力JSON> を書く
   ・終了コードで本体の後続動作を制御する
```

- 拡張は「YAML 設定ファイル」で登録します。
- 1つのイベントに複数の拡張を登録でき、`Priority` 順に呼ばれます。
- データの受け渡しは JSON（本ライブラリの DTO クラス）です。

> 補足: 現状サポートされるのは **exe 型** の拡張です。

---

## 2. 全体の流れ

1. あなたが拡張 exe を作る（C# コンソールアプリなど）。
2. YAML でイベントと exe を紐づけて登録する。
3. 本体が該当イベントに達すると、`-d <入力JSON>` を付けて exe を起動する。
4. exe は入力 JSON を `WorkManage.Contracts` の `InputData` 型にデシリアライズして処理する。
5. exe は結果を対応する `OutputData` 型の JSON にして **stdout** へ出力する。
6. exe は**終了コード**で本体の後続処理を指示する（下表）。

### 終了コード（`ExecutedReturnCode`）

| コード | 意味 | 本体の挙動 |
|---:|---|---|
| `0` | Continue | そのまま続行（既定） |
| `-1` | Cancel | 以降の処理を中断 |
| `1` | Fail | 失敗として中断 |
| `2` | Overwrite | 本体の既定処理を上書き（拡張の結果を採用） |

出力 JSON の `ExceptionText`（`OutputBase` の項目）に文字列を入れると、本体側で例外として扱われ**ユーザーにメッセージ表示**されます。

---

## 3. YAML での登録

拡張設定ファイル（本体の設定フォルダに配置）に、`Items` として関数拡張を追加します。

```yaml
Name: MyExtension
Description: 報告完了時に外部システムへ送信する拡張
Author: your-name
Version: 1.0.0
Items:
  - ExType: function          # 関数(イベント)拡張
    Name: send-on-reported
    ExtensionEventName: Reported   # ← ExtensionEvents の名前と一致させる
    Path: ex/MyExtension.exe       # 実行ファイル(YAMLからの相対 or 絶対)
    NeedWait: true                 # 出力/終了コードを待つ場合は true
    Priority: 100                  # 小さいほど先に実行
    Arguments: []                  # -d の前に付ける追加引数（任意）
```

`ExtensionEventName` は後述の `ExtensionEvents` 列挙体の**名前と完全一致**させます（不一致の登録は無視されます）。

---

## 4. イベント一覧（`WorkManage.ExtensionEvents`）

代表的な発火タイミングと、渡される入力 DTO の目安です（正確なプロパティは各 `InputData`/`OutputData` クラスを参照）。

| イベント | タイミング | 主な入出力 DTO |
|---|---|---|
| `Loading` / `Loaded` | 起動・読み込み時 | `LoadInputData` / `SavingInputData` |
| `LoadingProject` / `LoadedProject` | プロジェクト読み込み | `ProjectInputData` / `ProjectOutData` |
| `DataSaving` / `DataSaved` | データ保存前後 | `SavingInputData` |
| `SelectingTime` / `SelectedTime` | 時刻選択の前後 | `TimeSelectInputData` / `TimeSelectOutputData` |
| `ReportConfirming` / `Reporting` / `Reported` / `ReportGrouping` | 一括報告の各段階 | `ReportingInputData` / `ReportingOutData` |
| `ReportTimeSelecting` / `ReportTimeSelected` / `ReportTimeReported` | 「時刻を報告(打刻)」の各段階 | `TimeSelectInputData` / `TimeSelectOutputData` |
| `WorkReportGrouping` / `WorkReportConfirming` / `WorkReporting` / `WorkReported` | 「作業内容を報告」の各段階 | `ReportingInputData` / `ReportingOutData` |
| `OvertimeSelecting` / `OvertimeSelected` / `OvertimeCommitting` | 残業入力の各段階 | 残業関連 DTO |
| `CopyLog` / `SavedProject` | ログコピー・プロジェクト保存 | 各対応 DTO |
| `ReportTargetJudging` | 作業行を報告対象に含めるかの判定（起動時・行の変更時・報告前など。[5.1 章](#51-報告対象の判定reporttargetjudging)） | `ReportTargetInputData` / `ReportTargetOutData` |

代表的な DTO（`WorkManage.InputData` / `WorkManage.OutputData`）:

- `ReportingInputData` … `Works`(作業行), `StartTime`, `EndTime`
- `TimeSelectInputData` … `SelectedDate`, `StartTime`, `EndTime`
- `SavingInputData` … `Works`, `Date`
- `ReportTargetInputData` … `Trigger`(発生理由), `WorkDate`, `Works` / `ReportTargetOutData` … `Results`(`Id`, `IsReportTarget`, `Reason`)
- 出力系はすべて `OutputBase` を継承し、`ExceptionText` を持ちます。

作業行 1件は `WorkManage.Data.WorkViewItem`（`ProjectCode` / `ProjectName` / `Content` / `Tag` / `Memo` / `ProcessCode` / `ProcessName` / `WorkTime` / `WorkDay` / `CustomItems` / `IsReportTarget` など）で表されます。

---

## 5. 最小サンプル（C# コンソール拡張）

`WorkManage.Contracts` を参照した exe の例です。`Reported`（報告完了）で呼ばれ、受け取った作業を標準エラーにログ出力して正常終了します。

```csharp
using WorkManage.InputData;
using WorkManage.OutputData;

// 起動引数から -d <JSON> を取り出す
string? json = null;
for (int i = 0; i < args.Length - 1; i++)
    if (args[i] == "-d") { json = args[i + 1]; break; }

if (json is null) return 0; // 入力が無ければ何もしない(Continue)

// 入力JSONを Contracts の DTO にデシリアライズ
var input = ReportingInputData.FromJson(json);

// …ここで外部システム送信などの処理…
Console.Error.WriteLine($"reported works = {input?.Works.Count}, {input?.StartTime}〜{input?.EndTime}");

// 出力(必要なら)。ExceptionText を入れると本体側でエラー表示される
var output = new ReportingOutData();
Console.Out.Write(output.ToJson(false));

return 0; // 0 = Continue（続行）
```

ポイント:
- 入力/出力の JSON 変換は各 DTO の `FromJson` / `ToJson`（`WorkManage.Contracts` が提供）を使う。
- `-d` の次の引数が入力 JSON（`ProcessStartInfo.ArgumentList` 渡しなので手動アンエスケープ不要）。
- `NeedWait: true` のイベントでは stdout の JSON と終了コードが本体に読まれる。

### 5.1 報告対象の判定（`ReportTargetJudging`）

作業行を報告に含めるかどうかを拡張で決めるイベントです。拡張が「含めない」と返した行は、メイン画面で淡く表示され、右下の合計時間と報告に含まれなくなります。

- 発生した理由は入力の `Trigger` で分かります。

  | `Trigger` | いつ | 送られる行 |
  |---|---|---|
  | `Startup` | アプリ起動時 | 全行 |
  | `DataLoaded` | 日付を切り替えたとき | 全行 |
  | `RowAdded` | 作業時間を持った行が追加されたとき（貼り付けなど） | 追加された行 |
  | `RowChanged` | プロジェクト・工程・作業内容・タグ・カスタムカラムが変わったとき | 変わった行 |
  | `MeasureToggled` | 計測を開始・終了したとき | 開始・終了した行（作業時間0でも送る） |
  | `TimeAdded` | 時間調整などで作業時間が0から0以外になったとき | その行 |
  | `BeforeReport` | 報告の直前 | 全行 |

- 作業時間が0の行は送られません（`MeasureToggled` を除く）。
- `BeforeReport` 以外は裏で実行され、実行中ダイアログは出ません。エラーは画面に出ずログに残るだけです。
- `Results` には行ごとに `Id`（入力の `Id` をそのまま）と `IsReportTarget`（`true`=含める / `false`=含めない / `null`=判断しない）、任意で `Reason`（ツールチップに表示）を返します。返さなかった行は今の判定のままです。
- 複数の拡張があるときは AND で合成します（どれか1つでも `false` なら対象外）。
- `BeforeReport` で `Cancel` / `Fail` を返すと報告を中止します。それ以外の Trigger では判定が変わらないだけです。
- `NeedWait: true` で登録してください（`false` だと結果が読まれません）。

詳しい仕様は [拡張機能インターフェース仕様書](https://github.com/Rintaro-Sugishita/WorkManage-releases/blob/master/docs/extension-interface-spec.md) の「4.5 報告対象の判定」を参照してください。

#### サンプル: 休憩の行を報告対象外にする

作業内容に「昼休み」「休憩」を含む行を対象外にする拡張です。exe と YAML を同じフォルダに置き、YAML を設定画面の「拡張機能」タブからインポートします。

```yaml
Name: BreakTimeExcluder
Description: 作業内容に「昼休み」「休憩」を含む行を報告対象外にする
Author: Your Name
Version: 1.0.0
Items:
  - ExType: function
    Name: ExcludeBreakTime
    Description: 作業内容に「昼休み」「休憩」を含む行を報告対象外にする
    ExtensionEventName: ReportTargetJudging
    Path: BreakTimeExcluder.exe
    NeedWait: true   # 判定結果を本体に返すので true にする
```

```csharp
using WorkManage.InputData;
using WorkManage.OutputData;

// ReportTargetJudging のサンプル拡張。
// 作業内容に「昼休み」「休憩」を含む行を報告対象外(false)、それ以外を対象(true)にする。
//
// 注意: stdout には出力 JSON だけを書く。ログや診断は stderr に出す。

string[] keywords = ["昼休み", "休憩"];

var output = new ReportTargetOutData();
try
{
    // 起動引数から -d <JSON> を取り出す
    string? json = null;
    for (int i = 0; i < args.Length - 1; i++)
        if (args[i] == "-d") { json = args[i + 1]; break; }

    var input = json is null ? null : ReportTargetInputData.FromJson(json);
    if (input is null)
    {
        Console.Out.Write(output.ToJson(false)); // 判断しない(全行が今の判定のまま)
        return 0;
    }

    foreach (var work in input.Works)
    {
        var hit = keywords.FirstOrDefault(k => work.Content.Contains(k));
        output.Results.Add(new ReportTargetResult
        {
            Id = work.Id,                   // 入力の Id をそのまま返す
            IsReportTarget = hit is null,   // 含むなら false(対象外)
            Reason = hit is null ? null : $"作業内容に「{hit}」を含むため対象外",
        });
    }

    Console.Error.WriteLine($"[BreakTimeExcluder] trigger={input.Trigger}, works={input.Works.Count}");
    Console.Out.Write(output.ToJson(false));
    return 0; // Continue
}
catch (Exception ex)
{
    // 想定内のエラーは ExceptionText で本体へ伝える
    output.ExceptionText = $"BreakTimeExcluder でエラー: {ex.Message}";
    Console.Error.WriteLine(ex);
    Console.Out.Write(output.ToJson(false));
    return 0;
}
```

---

## 6. 例外・エラーを本体へ伝える

拡張の処理中にエラーが起きたとき、本体（WorkManage）へ**確実に**その情報を伝える方法は 2 つあります。

### 6.1 想定内のエラー（推奨）: `ExceptionText` で伝える

`OutputBase`（各 `OutputData` の基底）の `ExceptionText` に文字列を入れて **stdout に JSON 出力**すると、本体はそれを**例外として扱い、ユーザーにメッセージ表示したうえで以降の処理を中断**します（プロセスをクラッシュさせません）。

> ⚠ これは **`NeedWait: true` の関数拡張でのみ**有効です。`NeedWait: false`（撃ちっぱなし）では本体は stdout を読みません。

```csharp
using WorkManage.InputData;
using WorkManage.OutputData;

// 起動引数から -d <JSON> を取り出す
static string? GetArg(string[] args, string key)
{
    for (int i = 0; i < args.Length - 1; i++)
        if (args[i] == key) return args[i + 1];
    return null;
}

var output = new ReportingOutData();
try
{
    var json = GetArg(args, "-d");
    var input = json is null ? null : ReportingInputData.FromJson(json);

    if (input is null || input.Works.Count == 0)
        throw new InvalidOperationException("報告対象の作業がありません。");

    // …本処理（外部システム送信など）…

    Console.Out.Write(output.ToJson(false)); // stdout は JSON のみ
    return 0; // Continue（続行）
}
catch (Exception ex)
{
    // 想定内エラーはクラッシュさせず、ExceptionText で本体へ伝える。
    output.ExceptionText = $"MyExtension でエラー: {ex.Message}";
    Console.Error.WriteLine(ex);             // 詳細は stderr（ログ/イベントビューア向け）
    Console.Out.Write(output.ToJson(false)); // stdout は JSON のみ
    return 0; // 本体は ExceptionText を見てメッセージ表示し、以降を中断する
}
```

**本体側の挙動**: `ExceptionText` が空でなければ、その文字列がそのままユーザーに表示され、拡張チェーンは中断されます（終了コードは `0` のままで構いません。メッセージの伝達は `ExceptionText` が担います）。

### 6.2 想定外の例外（クラッシュ・ランタイム欠如など）

`ExceptionText` を設定できないまま拡張が異常終了した場合（未捕捉例外での終了、`.NET` ランタイム未インストールで起動失敗、非ゼロ終了コードなど）でも、本体は次を検知して「**拡張機能が異常終了しました（終了コード / stderr）**」を表示・記録します。

- `Process.Start` の失敗（exe が無い・起動不可）
- **stderr** への出力（本体が収集して表示・ログ）
- プロトコルの正規終了コード（`0`=Continue / `-1`=Cancel / `1`=Fail / `2`=Overwrite）**以外**の終了コード

ただしこの経路は**メッセージ内容を制御できない**ため、ユーザーに分かりやすく伝えたいエラーは **6.1 の `ExceptionText`** を使ってください。診断用の詳細（スタックトレース等）は **stderr** に出すと、異常終了時に本体側で拾われます。

### 6.3 使い分けの目安

| ケース | 返し方 |
|---|---|
| 想定内のエラーをユーザーへ知らせて中断したい | `ExceptionText` にメッセージ（推奨） |
| メッセージ不要で「失敗」として中断したい | 終了コード `1`(Fail) |
| 中断だけしたい（エラーではない） | 終了コード `-1`(Cancel) |
| 想定外のクラッシュ | そのまま異常終了で可（本体が検知）。詳細は stderr へ |

---

## 7. 注意点

- `ExtensionEventName` は `ExtensionEvents` の名称と大文字小文字まで一致させること。
- 出力 JSON は **stdout のみ**。ログや診断は **stderr** に出す（stdout を JSON 以外で汚さない）。
- 例外や失敗はプロセスをクラッシュさせず、`ExceptionText` か終了コードで返す方が本体で扱いやすい。
- 各イベントで渡る DTO の**正確なプロパティ**は、参照している `WorkManage.Contracts` の該当クラス定義を確認すること。
