# PDF出力フォーマット設計

## 画像分析結果

画像から読み取れるレイアウト構造：

### 上部セクション（基本情報）
- タイトル行：「第一製造部 セットアップシート（ / ）」
- 3行3列の表形式：
  - 左側列：客先、品名、品番
  - 中央列：ファイルNo、CADデータ（空欄）
  - 右側列：加工機械、作成日、作成者

### 中段セクション（工程・プログラム情報）
- 6行目：工程、工程（分）、工程（分）、空欄 | 材質
- 7行目：PRG(M) | 材寸
- 8行目：PRG(S) | 処理

### 下部セクション（工具リストとサブプログラム）
- 左側：N、T、工具コメント列（縦に長い）
- 中央：サブプログラム N番号（縦に長い）
- 右側：T、H、使用工具一覧（詳細）、突出、Z値

## 実装方針

1. HTML tableタグで表形式レイアウトを構築
2. border-collapseでセル境界を統一
3. 各セクションを個別のテーブルとして作成
4. 工具リストは動的に行数を調整
5. フォントサイズは小さめ（10-12px）で情報を詰め込む
6. セル内のpaddingを調整して見やすさを確保

## データマッピング

- 客先 → clientName
- 品名 → partName
- 品番 → partNumber
- 材質 → material
- 材寸 → materialSize
- 処理 → surfaceTreatment
- 作成者 → creator
- 作成日 → createdAt
- PRG(M) → programNumbers
- PRG(S) → subProgramNumbers
- 工具リスト → tools (toolName, toolDiameter, protrusion, bladeLength)
