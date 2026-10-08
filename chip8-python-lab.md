[目次へ戻る](https://github.com/bluehive/my-anki-deck-make/wiki/)

転載元：[CHIP-8 × Python 学習ノート](https://chip8-python-lab.greenhive2025.chatgpt.site)

<a name="top"></a>

SCRATCH から、その次へ

# 仕様を読み、 Pythonで動かす。

if、繰り返し、リストを知っていれば、ここから始められます。小さな仮想マシンCHIP-8を題材に、規則をコードへ、コードをテストへつなげましょう。

[**01**Pythonの入口](#lesson-0)[**02**CHIP-8の仕組み](#lesson-5)[**03**仕様を書く](#lesson-9)[**04**Pythonで実装する](#lesson-12)

**この教材のゴール**

64×32の画面に顔を描く最小コア。元リポジトリの12種類の命令を扱います。各レッスンは「読む → 小さく試す → 結果を確かめる」の順です。短い区切りで進めてください。

<a name="lesson-0"></a>

01 / Pythonの入口 · LESSON 01

## 変数と型：Scratchの箱をPythonで書く

変数は値に付ける名前です。Pythonでは「変数を8にする」を `x = 8` と書きます。整数は int、真偽は bool、文字列は str。型注釈は読み手や検査ツールへの説明で、実行時に値を自動で制限する機能ではありません。

```python
x: int = 8
pressed: bool = False
name: str = "CHIP-8"
print(x + 4)  # 12
```

**手を動かす**

xを62に変え、x % 64を表示する。さらにxを66にする。

答え合わせの観点

62、2。%は割った余り。画面の開始座標を範囲内に収めるときに使います。

<a name="lesson-1"></a>

01 / Pythonの入口 · LESSON 02

## リストとバイト列：0から数える

Scratchのリストは先頭が1番。Pythonは0番です。レジスタ16個なら、添字は0〜15。bytearrayは0〜255の整数を入れられる、書き換え可能なバイト列です。bytesは書き換えられません。

```python
v: list[int] = [0] * 16
v[1] = 8
memory: bytearray = bytearray(4096)
memory[0x200:0x202] = bytes((0x61, 0x08))
print(memory[512])  # 97 = 0x61
```

**手を動かす**

v[15]に1を入れ、v[0]とv[15]を表示する。

答え合わせの観点

0と1。V0とVFは別の場所です。0xは16進表記で、0xFは15、0x200は512です。

<a name="lesson-2"></a>

01 / Pythonの入口 · LESSON 03

## 条件と繰り返し：字下げも文法

ifやforの後ろにはコロンを書き、処理を4空白で字下げします。range(4)は0、1、2、3。==は比較、=は代入です。CHIP-8の命令を繰り返し実行する入口になります。

```python
v: list[int] = [0] * 16
for _ in range(4):
    v[1] = (v[1] + 1) % 256
if v[1] == 4:
    print("4命令ぶん進んだ")
```

**手を動かす**

初期値を254にし、4回足すとどうなるか予測する。

答え合わせの観点

2。255の次は0に戻す規則を、% 256で表しています。Pythonの整数そのものに8bit制限はありません。

<a name="lesson-3"></a>

01 / Pythonの入口 · LESSON 04

## 関数・クラス・例外・テスト

関数はScratchの「定義」ブロックに近いものです。クラスは関連する状態と操作をまとめる設計図、selfは操作対象の機械です。例外は失敗を呼び出し側へ知らせます。テストは期待する結果と実際を比べる、小さなプログラムです。

```python
def add_byte(value: int, amount: int) -> int:
    """8bitの範囲で足し算する。"""
    return (value + amount) & 0xFF

assert add_byte(255, 2) == 1
```

**手を動かす**

引数の型と戻り値の型を読み、add\_byte(10, 3)の結果を書く。

答え合わせの観点

引数は2つともint、戻り値もint、結果は13。-> Noneは値を返すための関数ではない、という意味です。

<a name="lesson-4"></a>

01 / Pythonの入口 · LESSON 05

## ビット演算：命令を切り分ける道具

1bitは0か1。4bitをニブル、8bitをバイトと呼びます。16進の1桁が4bitに対応します。&は共に1の場所を残すAND、|はどちらかが1なら1のOR、^は異なるなら1のXOR。<<と>>はビットを左右へ移します。

```python
opcode: int = (0x61 << 8) | 0x08  # 0x6108
x: int = (opcode >> 8) & 0xF     # 1
nn: int = opcode & 0xFFF        # 0x108
print(hex(opcode), x, hex(nnn))
```

**手を動かす**

0xD125のx、y、nを求める。

答え合わせの観点

x=1、y=2、n=5。x=(opcode >> 8)&0xF、y=(opcode >> 4)&0xF、n=opcode&0xFです。

<a name="lesson-5"></a>

02 / CHIP-8の仕組み · LESSON 06

## CHIP-8は小さな仮想マシン

CHIP-8は実在するCPUの名前ではなく、プログラムを読み取って実行する仮想マシンです。ここではその「プロセッサの役割」をPythonで再現します。命令のバイト列はデータとして置き、Python側のifがその意味を実行します。

| Scratchでの経験 | 今回の対応 |
| --- | --- |
| 変数・リスト | Vレジスタとメモリ |
| 処理の並び | メモリ上の命令列 |
| 条件で処理を飛ばす | 比較とPCの変更 |
| ペンで点を描く | 画面バッファの真偽値 |

**手を動かす**

Pythonのif文と、CHIP-8の比較命令はどこでつながる？

答え合わせの観点

CHIP-8命令をdecodeしてから、Pythonのifで条件を調べ、PCを更新します。Pythonがホスト、CHIP-8プログラムが実行される側です。

<a name="lesson-6"></a>

02 / CHIP-8の仕組み · LESSON 07

## 状態：機械が覚えているもの

| 状態 | 大きさ・初期値 | 用途 |
| --- | --- | --- |
| memory | 4096 byte | 命令・画像・フォント |
| display | 64列 × 32行、False | 点灯の記録 |
| v | 16個、各0〜255 | V0〜VF。VFはフラグにも使う |
| i / pc | 初期0 / 0x200 | 画像の番地 / 次に読む命令の番地 |
| stack / sp | 16段 / 0 | 戻り先 / 深さ |
| delay / sound | 初期0 | 独立した60Hzで減算 |
| keys | 16個、False | 0〜Fの押下状態 |

画面はdisplay[y][x]です。座標の順番とリストの添字の順番が異なるので、コメントとテストで確認しましょう。

**手を動かす**

メモリ4096バイトで最後の添字はいくつ？

答え合わせの観点

4095（0xFFF）。16bitのPCでも、この実装でアクセスできるメモリは4KBです。

<a name="lesson-7"></a>

02 / CHIP-8の仕組み · LESSON 08

## 1命令を読む・解釈する・実行する

01 Fetch  
2バイト読む02 Decode  
必要な桁を取り出す03 Execute  
状態を変更する

0x200に0x61、0x201に0x08があれば、命令は0x6108。先にPCを0x202へ進め、その後V1へ8を格納します。ジャンプはこのPCを上書きします。

```python
hi: int = memory[pc]
lo: int = memory[pc + 1]
opcode: int = (hi << 8) | lo
pc += 2
```

**手を動かす**

PC=0x200でCALL 0x300を実行したとき、保存する戻り先は？

答え合わせの観点

0x202。Fetchで進んだPCを保存してから0x300へ移します。

<a name="lesson-8"></a>

02 / CHIP-8の仕組み · LESSON 09

## 描画：画像を置くより「反転する」

スプライトは1行1バイト、最大8点幅です。0xF0は二進数11110000なので、左の4点だけ反転します。0と1が異なるときだけ結果が1になるXORを使うため、同じ場所へ2回描くと消えます。既存の点灯画素を消したらVF=1です。

| 元の画素 | 画像のビット | 描画後 |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0（衝突） |

開始座標だけ64と32で余りを取ります。その先で右端・下端を越える部分は切り落とします。これは参照実装の選択で、CHIP-8の派生によって動作差があります。

**手を動かす**

x=62で0xFFを描くと、何点光る？

答え合わせの観点

2点。x=62と63だけです。左端へ折り返しません。

<a name="lesson-9"></a>

03 / 仕様を書く · LESSON 10

## コードの前に仕様を書く

仕様は「実装が満たす約束」です。入力、状態変化、失敗、確認方法をセットで書きます。この教材の到達点は、参照リポジトリと同じ12種類の命令を持つ最小コアです。全ゲームを動かす完成版ではありません。

| 項目 | 採用する約束 |
| --- | --- |
| 読み込み | bytesを指定番地に置く。範囲外はValueError |
| Fetch | 上位→下位の2バイト。PCは先に2進める |
| 8bit加算 | 7XNNは下位8bitのみ残し、VFを変更しない |
| 描画 | 開始座標の剰余、XOR、端はクリップ、消えたらVF=1 |
| スタック | 16段。空のRETと溢れたCALLはRuntimeError |
| 未知命令 | UnknownOpcodeで停止する |
| タイマ | cycleでは減らさない。tick\_timersを別に呼ぶ |
| 入力 | set\_keyで設定。参照実装はVxの下位4bitをキー番号にする |

**手を動かす**

7XNNの仕様を「入力→結果→テスト」で1文にする。

答え合わせの観点

V1=255で7102を実行するとV1=1になり、VFは以前の値のまま。255+2の境界テストで確認します。

<a name="lesson-10"></a>

03 / 仕様を書く · LESSON 11

## 命令の契約と対応表

| 命令 | 実装する意味 |
| --- | --- |
| 00E0 | 画面を全部Falseに |
| 00EE | 戻り先を取り出してPCへ |
| 1NNN | PC = NNN |
| 2NNN | 進んだPCを保存し、NNNへ |
| 3XNN / 4XNN | 等しい / 等しくないなら次を飛ばす |
| 6XNN | Vx = NN |
| 7XNN | Vx = (Vx + NN) & 0xFF |
| ANNN | I = NNN |
| DXYN | Vx,VyへN行をXOR描画 |
| EX9E / EXA1 | 押下 / 非押下なら次を飛ばす |

NNは8bitの数値、NNNは12bitの番地、XとYはレジスタ番号です。DXYNのNは高さです。D110は高さ0で、D101がV1,V0に高さ1の描画です。

8XY\*、5XY0、9XY0、BNNN、CXNN、FX\*\*、0NNNは未実装です。シフトやFX55/FX65のCOSMAC／SCHIP差も、このコアにはまだありません。

**手を動かす**

6108、7102、A300を順に実行した結果は？

答え合わせの観点

V1=10、I=0x300、PCは初期値から6進みます。VFは変わりません。

<a name="lesson-11"></a>

03 / 仕様を書く · LESSON 12

## テストに変換する：正常系と境界

| 約束 | 検証する例 |
| --- | --- |
| 読み込み・初期値 | PC=0x200、フォントが先頭にある |
| 描画 | 顔の全点灯座標を比較する |
| XORと衝突 | 同じ点を2回描いて消え、VF=1 |
| 画面端 | x=62で8bit描画して2点だけ |
| 流れ | CALL→RETと比較スキップ |
| 失敗 | 未知命令、範囲外、スタックの空・満杯 |
| タイマ | 0を下回らず、cycleでは減らない |

「画面がそれらしく見える」だけでは、余計な点やPCのずれを見逃します。数値と座標を比較すると、間違えた規則を絞れます。

**手を動かす**

加算のテストでVFを0にするだけで、変更しない約束を十分に調べられる？

答え合わせの観点

いいえ。VF=1にして実行し、1のままかも確認します。いつも0へ書き換える誤実装を見つけられます。

<a name="lesson-12"></a>

04 / Pythonで実装する · LESSON 13

## Step 1：環境と最初のファイル

Python 3.12以降を用意します。教材ZIPを展開し、courseフォルダで次を実行してください。外部パッケージは不要です。端末のpythonが見つからない環境ではpython3に読み替えます。

```python
python --version
python -m unittest discover -s tests -v
python -m chip8.cli
```

ダウンロード版は完成例です。練習用フォルダを別に作り、chip8/\_\_init\_\_.py（空）、chip8/machine.py、tests/test\_machine.pyを置いて、一段ずつ書き進めます。各段階のコードはmachine.pyのChip8クラスへ追加します。抜粋だけを別ファイルに貼って動かすものではありません。

**手を動かす**

まず完成例のテストを実行する。

答え合わせの観点

OKが出れば比較用の基準ができました。失敗時は実行場所、Pythonのバージョン、フォルダ名を確認します。

<a name="lesson-13"></a>

04 / Pythonで実装する · LESSON 14

## Step 2：状態を初期化してROMを置く

Chip8クラスに状態をまとめます。二次元リストは各行を別々に生成します。[[False]\*64]\*32だと同じ行が共有され、1点変えるだけで複数行が変わります。

```python
class Chip8:
    def __init__(self) -> None:
        self.memory: bytearray = bytearray(4096)
        self.display: list[list[bool]] = [
            [False] * 64 for _ in range(32)
        ]
        self.v: list[int] = [0] * 16
        self.i: int = 0
        self.pc: int = 0x200
        # 続いてstack、sp、delay、sound、keysを追加する。
```

```python
def load(self, program: bytes, address: int = PROGRAM_START) -> None:
        end = address + len(program)
        if address < 0 or end > MEMORY_SIZE:
            raise ValueError(f"プログラムがメモリ外: 0x{address:03X}..0x{end:03X}")
        self.memory[address:end] = program
        self.pc = address
```

**手を動かす**

Chip8を2台作り、片方のV1を変えてもう片方に影響しないか確かめる。

答え合わせの観点

各機械のvは独立したリストです。完成版ではフォント80バイトも初期化で置きます。

<a name="lesson-14"></a>

04 / Pythonで実装する · LESSON 15

## Step 3：FetchとDecodeを実装する

2バイトを16bit命令へ結合します。PCを2進める場所はFetchの1か所に集め、Execute側で毎回進めないようにします。

```python
def _fetch(self) -> int:
        if self.pc < 0 or self.pc + 1 >= MEMORY_SIZE:
            raise UnknownOpcode(0, self.pc)
        hi = self.memory[self.pc]
        lo = self.memory[self.pc + 1]
        pc = self.pc
        self.pc = (self.pc + 2) & 0xFFFF
        return (hi << 8) | lo

    def _execute(self, opcode: int) -> None:
        op = (opcode & 0xF000) >> 12
        x = (opcode & 0x0F00) >> 8
        y = (opcode & 0x00F0) >> 4
        n = opcode & 0x000F
        nn = opcode & 0x00FF
        nnn = opcode & 0x0FFF
```

**手を動かす**

6108でop、x、y、n、nn、nnnを予測する。

答え合わせの観点

6、1、0、8、8、0x108。必要な部分だけ命令ごとに利用します。\_executeの続きは次の段階で追加します。

<a name="lesson-15"></a>

04 / Pythonで実装する · LESSON 16

## Step 4：格納・加算・ジャンプから始める

最初は6XNN、7XNN、ANNN、1NNNの4つを実装します。どの命令にも一致しなければ例外を出します。cycleを追加すると、Fetch→Executeを1回ずつ試せます。

```python
if op == 0x6:
            self.v[x] = nn
            return
        if op == 0x7:
            self.v[x] = (self.v[x] + nn) & 0xFF
            return
        if op == 0xA:
            self.i = nnn
            return
        if op == 0x1:
            self.pc = nnn
            return
        raise UnknownOpcode(opcode, (self.pc - 2) & 0xFFFF)
```

```python
def cycle(self) -> int:
        """命令を 1 つ実行し、オペコードを返す。タイマは減らさない。"""
        if self.halted:
            raise UnknownOpcode(self.last_opcode, self.pc)
        opcode = self._fetch()
        self.last_opcode = opcode
        try:
            self._execute(opcode)
        except UnknownOpcode:
            self.halted = True
            raise
        return opcode

    def run(self, steps: int) -> int:
        """最大 steps 命令。未知命令で止まったら、実行済み命令数を返す。"""
        done = 0
        for _ in range(steps):
            try:
                self.cycle()
            except UnknownOpcode:
                break
            done += 1
        return done
```

**手を動かす**

6108、7102を読み込み、cycleを2回呼んでV1を見る。

答え合わせの観点

10。run(2)でも同じです。runは未知命令を捕まえて実行済み数を返すので、例外を試すテストではcycleを使います。

<a name="lesson-16"></a>

04 / Pythonで実装する · LESSON 17

## Step 5：条件とサブルーチンを加える

3XNNと4XNNは条件に合うとPCをさらに2進めます。CALLは次の命令の番地を保存し、RETがその番地へ戻ります。スタックは計算用の数値ではなく、戻り先の番地専用です。

```python
if op == 0x3:
            if self.v[x] == nn:
                self.pc = (self.pc + 2) & 0xFFFF
            return
        if op == 0x4:
            if self.v[x] != nn:
                self.pc = (self.pc + 2) & 0xFFFF
            return
```

```python
def _call(self, nnn: int) -> None:
        if self.sp >= STACK_DEPTH:
            raise RuntimeError("コールスタックが溢れた")
        self.stack[self.sp] = self.pc
        self.sp += 1
        self.pc = nnn

    def _ret(self) -> None:
        if self.sp <= 0:
            raise RuntimeError("空のコールスタックから戻ろうとした")
        self.sp -= 1
        self.pc = self.stack[self.sp]
```

\_executeへ00EE→\_ret、2NNN→\_callの分岐を追加します。順番は完成版で確認してください。

**手を動かす**

空のstackからRETしたときに何が起きるべきか書く。

答え合わせの観点

RuntimeError。空のスタックを読み、その値で実行を続けてはいけません。

<a name="lesson-17"></a>

04 / Pythonで実装する · LESSON 18

## Step 6：顔を描いて衝突を調べる

00E0→\_cls、DXYN→\_drawの分岐を追加します。まず1画素、次に画面端、最後に顔の全画素をテストします。VxやVyにVFを使っても壊れないよう、座標を保存してからVFを0にします。

```python
def _draw(self, x: int, y: int, n: int) -> None:
        """DXYN。開始座標だけ剰余。端はクリップ。画素は XOR。消したら VF=1。"""
        vx = self.v[x] % DISPLAY_WIDTH
        vy = self.v[y] % DISPLAY_HEIGHT
        self.v[0xF] = 0
        for row in range(n):
            py = vy + row
            if py >= DISPLAY_HEIGHT:
                break
            sprite = self.memory[(self.i + row) & 0xFFF]
            for bit in range(8):
                px = vx + bit
                if px >= DISPLAY_WIDTH:
                    break
                if sprite & (0x80 >> bit):
                    if self.display[py][px]:
                        self.v[0xF] = 1
                    self.display[py][px] = not self.display[py][px]
```

参照実装は画像の読取番地にも & 0xFFF を使い、4KBの末尾から先頭へ折り返します。画面端のクリップとは別の規則です。画面更新と端末への表示も別操作です。

**手を動かす**

I=0x300、memory[0x300]=0x80で同じ点を2回描く。

答え合わせの観点

1回目は点灯・VF=0、2回目は消灯・VF=1です。

<a name="lesson-18"></a>

04 / Pythonで実装する · LESSON 19

## Step 7：入力とタイマを別の操作にする

キーは対話入力ではなく、set\_keyで状態を渡します。EX9EとEXA1はその状態を見てスキップします。tick\_timersは60Hzの呼び出し側から使う操作です。命令1回ごとに減らすと、CPU速度でタイマの速さが変わってしまいます。

```python
def set_key(self, key: int, pressed: bool) -> None:
        if not 0 <= key <= 0xF:
            raise ValueError(f"キーは 0–F: {key}")
        self.keys[key] = pressed
```

```python
def tick_timers(self) -> None:
        """60Hz 側。命令サイクルとは別。CLI は命令 N 回につき 1 回呼ぶ。"""
        if self.delay > 0:
            self.delay -= 1
        if self.sound > 0:
            self.sound -= 1
```

完成例のCLIは11命令ごとに1回減らす目安です。正確な実時間60Hz、ウィンドウ、音の出力、FX系の命令はこの教材の範囲外です。

**手を動かす**

delay=2でtick\_timersを3回呼んだ結果を予測する。

答え合わせの観点

1、0、0。0を下回りません。

<a name="lesson-19"></a>

04 / Pythonで実装する · LESSON 20

## Step 8：テストを実行し、完成例と照合する

テスト名に「何を保証するか」を書きます。準備→操作→結果確認の順に並べると読めるテストになります。下は加算の具体例です。

```python
import unittest
from chip8.machine import Chip8

class AddTests(unittest.TestCase):
    def test_add_wraps_and_preserves_vf(self) -> None:
        machine = Chip8()
        machine.v[0xF] = 1  # VFを変更しないことも確かめる
        machine.load(bytes((0x61, 0xFF, 0x71, 0x02)))
        machine.run(2)
        self.assertEqual(machine.v[1], 1)
        self.assertEqual(machine.v[0xF], 1)
```

下の完成コードとテストは参照リポジトリの実装です。追加テストでは読取境界、スタックの空・満杯、タイマ、独立した行も確認しています。型注釈は引数と戻り値に付いています。

**手を動かす**

顔デモはなぜPC=0x205から始める？

答え合わせの観点

0x200〜0x204が5バイトの画像だからです。0x200から命令として読むとF090などの未知命令になります。

<a name="complete"></a>

REFERENCE / 実行できる完成例

## コードを読んで、結果を確かめる。

完成例と元のテスト、教材用の追加テストをまとめました。ZIPを展開し、courseでコマンドを実行します。

[教材コードZIPをダウンロード](course.zip)

```python
python -m unittest discover -s tests -v
python -m chip8.cli
```

machine.py — 型注釈付きコア

```python
"""CHIP-8 機械。Fetch → Decode → Execute。

正本:
- 命令の意味: docs/CHIP-8-命令セット.md（mattmikolay / COSMAC）
- 状態の切り方と描画: docs/chip8-part1-仕様.md

この最小コアが実行するのは次だけである。
00E0 00EE 1NNN 2NNN 3XNN 4XNN 6XNN 7XNN ANNN DXYN EX9E EXA1
それ以外は UnknownOpcode で止める。0NNN（RCA 1802 呼び出し）は実装しない。

シフトと FX55/FX65 は未実装なので、COSMAC / SCHIP の差はまだ分岐に出ない。
文書の正本は COSMAC 側である。
"""

from __future__ import annotations

DISPLAY_WIDTH = 64
DISPLAY_HEIGHT = 32
MEMORY_SIZE = 4096
PROGRAM_START = 0x200
STACK_DEPTH = 16
REGISTER_COUNT = 16
FONT_SIZE = 80

# 数字 0–F。各 5 バイト。メモリ先頭へ置く。
FONT: tuple[int, ...] = (
    0xF0, 0x90, 0x90, 0x90, 0xF0,  # 0
    0x20, 0x60, 0x20, 0x20, 0x70,  # 1
    0xF0, 0x10, 0xF0, 0x80, 0xF0,  # 2
    0xF0, 0x10, 0xF0, 0x10, 0xF0,  # 3
    0x90, 0x90, 0xF0, 0x10, 0x10,  # 4
    0xF0, 0x80, 0xF0, 0x10, 0xF0,  # 5
    0xF0, 0x80, 0xF0, 0x90, 0xF0,  # 6
    0xF0, 0x10, 0x20, 0x40, 0x40,  # 7
    0xF0, 0x90, 0xF0, 0x90, 0xF0,  # 8
    0xF0, 0x90, 0xF0, 0x10, 0xF0,  # 9
    0xF0, 0x90, 0xF0, 0x90, 0x90,  # A
    0xE0, 0x90, 0xE0, 0x90, 0xE0,  # B
    0xF0, 0x80, 0x80, 0x80, 0xF0,  # C
    0xE0, 0x90, 0x90, 0x90, 0xE0,  # D
    0xF0, 0x80, 0xF0, 0x80, 0xF0,  # E
    0xF0, 0x80, 0xF0, 0x80, 0x80,  # F
)


class UnknownOpcode(Exception):
    """このコアが実行しないオペコード。テストが落ちる方が、黙って進むよりよい。"""

    def __init__(self, opcode: int, pc: int) -> None:
        self.opcode = opcode & 0xFFFF
        self.pc = pc & 0xFFFF
        super().__init__(f"未知のオペコード 0x{self.opcode:04X}（fetch 前 PC=0x{self.pc:04X}）")


class Chip8:
    """メモリ・画面・レジスタ・入力を 1 つの機械に置く。"""

    def __init__(self) -> None:
        self.memory = bytearray(MEMORY_SIZE)
        self.display = [[False] * DISPLAY_WIDTH for _ in range(DISPLAY_HEIGHT)]
        self.v = [0] * REGISTER_COUNT
        self.i = 0
        self.pc = PROGRAM_START
        self.stack = [0] * STACK_DEPTH
        self.sp = 0
        self.delay = 0
        self.sound = 0
        # 16 キー。押下は set_key。描画ループとは分ける。
        self.keys = [False] * 16
        self.memory[:FONT_SIZE] = bytes(FONT)
        self.halted = False
        self.last_opcode = 0

    def reset(self) -> None:
        self.__init__()

    def load(self, program: bytes, address: int = PROGRAM_START) -> None:
        end = address + len(program)
        if address < 0 or end > MEMORY_SIZE:
            raise ValueError(f"プログラムがメモリ外: 0x{address:03X}..0x{end:03X}")
        self.memory[address:end] = program
        self.pc = address

    def set_key(self, key: int, pressed: bool) -> None:
        if not 0 <= key <= 0xF:
            raise ValueError(f"キーは 0–F: {key}")
        self.keys[key] = pressed

    def pixel(self, x: int, y: int) -> bool:
        return self.display[y][x]

    def lit_pixels(self) -> list[tuple[int, int]]:
        return [
            (x, y)
            for y in range(DISPLAY_HEIGHT)
            for x in range(DISPLAY_WIDTH)
            if self.display[y][x]
        ]

    def render_text(self, on: str = "█", off: str = " ") -> str:
        """端末確認用。本番ログにはしない。"""
        rows = []
        for y in range(DISPLAY_HEIGHT):
            rows.append("".join(on if self.display[y][x] else off for x in range(DISPLAY_WIDTH)))
        return "\n".join(rows)

    def tick_timers(self) -> None:
        """60Hz 側。命令サイクルとは別。CLI は命令 N 回につき 1 回呼ぶ。"""
        if self.delay > 0:
            self.delay -= 1
        if self.sound > 0:
            self.sound -= 1

    def cycle(self) -> int:
        """命令を 1 つ実行し、オペコードを返す。タイマは減らさない。"""
        if self.halted:
            raise UnknownOpcode(self.last_opcode, self.pc)
        opcode = self._fetch()
        self.last_opcode = opcode
        try:
            self._execute(opcode)
        except UnknownOpcode:
            self.halted = True
            raise
        return opcode

    def run(self, steps: int) -> int:
        """最大 steps 命令。未知命令で止まったら、実行済み命令数を返す。"""
        done = 0
        for _ in range(steps):
            try:
                self.cycle()
            except UnknownOpcode:
                break
            done += 1
        return done

    def _fetch(self) -> int:
        if self.pc < 0 or self.pc + 1 >= MEMORY_SIZE:
            raise UnknownOpcode(0, self.pc)
        hi = self.memory[self.pc]
        lo = self.memory[self.pc + 1]
        pc = self.pc
        self.pc = (self.pc + 2) & 0xFFFF
        return (hi << 8) | lo

    def _execute(self, opcode: int) -> None:
        op = (opcode & 0xF000) >> 12
        x = (opcode & 0x0F00) >> 8
        y = (opcode & 0x00F0) >> 4
        n = opcode & 0x000F
        nn = opcode & 0x00FF
        nnn = opcode & 0x0FFF

        if opcode == 0x00E0:
            self._cls()
            return
        if opcode == 0x00EE:
            self._ret()
            return
        if op == 0x1:
            self.pc = nnn
            return
        if op == 0x2:
            self._call(nnn)
            return
        if op == 0x3:
            if self.v[x] == nn:
                self.pc = (self.pc + 2) & 0xFFFF
            return
        if op == 0x4:
            if self.v[x] != nn:
                self.pc = (self.pc + 2) & 0xFFFF
            return
        if op == 0x6:
            self.v[x] = nn
            return
        if op == 0x7:
            self.v[x] = (self.v[x] + nn) & 0xFF
            return
        if op == 0xA:
            self.i = nnn
            return
        if op == 0xD:
            self._draw(x, y, n)
            return
        if op == 0xE and nn == 0x9E:
            if self.keys[self.v[x] & 0xF]:
                self.pc = (self.pc + 2) & 0xFFFF
            return
        if op == 0xE and nn == 0xA1:
            if not self.keys[self.v[x] & 0xF]:
                self.pc = (self.pc + 2) & 0xFFFF
            return
        raise UnknownOpcode(opcode, (self.pc - 2) & 0xFFFF)

    def _cls(self) -> None:
        for row in self.display:
            for x in range(DISPLAY_WIDTH):
                row[x] = False

    def _call(self, nnn: int) -> None:
        if self.sp >= STACK_DEPTH:
            raise RuntimeError("コールスタックが溢れた")
        self.stack[self.sp] = self.pc
        self.sp += 1
        self.pc = nnn

    def _ret(self) -> None:
        if self.sp <= 0:
            raise RuntimeError("空のコールスタックから戻ろうとした")
        self.sp -= 1
        self.pc = self.stack[self.sp]

    def _draw(self, x: int, y: int, n: int) -> None:
        """DXYN。開始座標だけ剰余。端はクリップ。画素は XOR。消したら VF=1。"""
        vx = self.v[x] % DISPLAY_WIDTH
        vy = self.v[y] % DISPLAY_HEIGHT
        self.v[0xF] = 0
        for row in range(n):
            py = vy + row
            if py >= DISPLAY_HEIGHT:
                break
            sprite = self.memory[(self.i + row) & 0xFFF]
            for bit in range(8):
                px = vx + bit
                if px >= DISPLAY_WIDTH:
                    break
                if sprite & (0x80 >> bit):
                    if self.display[py][px]:
                        self.v[0xF] = 1
                    self.display[py][px] = not self.display[py][px]
```

demo.py — 顔と4命令

```python
"""組み込みデモ。外部 ROM を同梱しない。

レイアウトは Part 1 のテストと同じ考え方である。
スプライトを 0x200、命令をその直後に置き、PC は命令の先頭から始める。

描くのは 8×5 の顔である。
  █ █ █ █
  █     █
  █ █ █ █
  █     █
  █ █ █ █
"""

from chip8.machine import PROGRAM_START, Chip8

# 5 バイト。各バイトの上位 4 ビットだけが点灯する。
FACE = bytes((0xF0, 0x90, 0xF0, 0x90, 0xF0))

# 6XNN / ANNN / DXYN。X=1 に列 8、Y=2 に行 4。I はスプライト先頭。
FACE_PROGRAM = bytes((
    0x61, 0x08,  # LD V1, 8
    0x62, 0x04,  # LD V2, 4
    0xA2, 0x00,  # LD I, 0x200（load_face がスプライトをここへ置く）
    0xD1, 0x25,  # DRW V1, V2, 5
))

SPRITE_ADDRESS = PROGRAM_START
CODE_ADDRESS = PROGRAM_START + len(FACE)
# face.ch8 はスプライト 5 バイトの直後に命令がある。PC はそこから。
FACE_ENTRY = CODE_ADDRESS


def face_rom() -> bytes:
    """0x200 から連続したバイト列。CLI がファイルとしても読める。"""
    return FACE + FACE_PROGRAM


def load_face(machine: Chip8) -> None:
    machine.load(face_rom(), SPRITE_ADDRESS)
    machine.pc = CODE_ADDRESS
```

test\_machine.py — 元のコアテスト

```python
"""Part 1 の最小テスト。ROM ファイルは読まない。画素が点灯しているかを見る。"""

from __future__ import annotations

import unittest

from chip8.demo import CODE_ADDRESS, FACE, load_face
from chip8.machine import FONT, PROGRAM_START, Chip8, UnknownOpcode


def word(opcode: int) -> bytes:
    return bytes(((opcode >> 8) & 0xFF, opcode & 0xFF))


class FontTests(unittest.TestCase):
    def test_font_sits_at_the_start_of_memory(self) -> None:
        machine = Chip8()
        self.assertEqual(bytes(machine.memory[: len(FONT)]), bytes(FONT))
        self.assertEqual(machine.pc, PROGRAM_START)


class DrawTests(unittest.TestCase):
    def test_face_sprite_lights_the_expected_pixels(self) -> None:
        machine = Chip8()
        load_face(machine)
        self.assertEqual(machine.pc, CODE_ADDRESS)
        self.assertEqual(bytes(machine.memory[PROGRAM_START : PROGRAM_START + 5]), FACE)

        done = machine.run(4)
        self.assertEqual(done, 4)
        self.assertEqual(machine.v[1], 8)
        self.assertEqual(machine.v[2], 4)
        self.assertEqual(machine.v[0xF], 0)

        # 開始 (8, 4)。各行の上位 4 ビット。0xF0 は 4 点、0x90 は両端だけ。
        expected = []
        for row, byte in enumerate(FACE):
            for bit in range(8):
                if byte & (0x80 >> bit):
                    expected.append((8 + bit, 4 + row))
        self.assertEqual(machine.lit_pixels(), expected)
        text = machine.render_text(on="#", off=".")
        self.assertIn("####", text.splitlines()[4])

    def test_collision_sets_vf_and_xor_clears(self) -> None:
        machine = Chip8()
        machine.memory[0x300] = 0x80
        program = word(0x6100) + word(0x6200) + word(0xA300) + word(0xD011) + word(0xD011)
        machine.load(program)
        machine.run(4)
        self.assertTrue(machine.pixel(0, 0))
        self.assertEqual(machine.v[0xF], 0)
        machine.cycle()
        self.assertFalse(machine.pixel(0, 0))
        self.assertEqual(machine.v[0xF], 1)

    def test_draw_clips_at_the_edge(self) -> None:
        machine = Chip8()
        machine.memory[0x300] = 0xFF
        # LD V1,62 / LD V0,0 / LD I,0x300 / DRW V1,V0,1
        # DXYN の N は最下位ニブル。0xD110 は高さ 0 になるので、高さ 1 は 0xD101。
        program = word(0x613E) + word(0x6000) + word(0xA300) + word(0xD101)
        machine.load(program)
        machine.run(4)
        self.assertTrue(machine.pixel(62, 0))
        self.assertTrue(machine.pixel(63, 0))
        self.assertEqual(len(machine.lit_pixels()), 2)


class ControlTests(unittest.TestCase):
    def test_call_and_ret(self) -> None:
        # 0x200: CALL 0x206 / LD V1,1 / JP 0x204
        # 0x206: LD V1,9 / RET
        program = word(0x2206) + word(0x6101) + word(0x1204) + word(0x6109) + word(0x00EE)
        machine = Chip8()
        machine.load(program)
        machine.run(3)
        self.assertEqual(machine.v[1], 9)
        self.assertEqual(machine.sp, 0)
        machine.cycle()
        self.assertEqual(machine.v[1], 1)

    def test_add_wraps_without_carry(self) -> None:
        machine = Chip8()
        machine.load(word(0x61FF) + word(0x7102))
        machine.run(2)
        self.assertEqual(machine.v[1], 1)
        self.assertEqual(machine.v[0xF], 0)

    def test_cls(self) -> None:
        machine = Chip8()
        machine.display[0][0] = True
        machine.load(word(0x00E0))
        machine.cycle()
        self.assertEqual(machine.lit_pixels(), [])

    def test_skip_equal_and_not_equal(self) -> None:
        machine = Chip8()
        # V1=1, SE V1,1 → skip LD V2,9, then LD V2,3
        machine.load(word(0x6101) + word(0x3101) + word(0x6209) + word(0x6203))
        machine.run(3)
        self.assertEqual(machine.v[2], 3)

    def test_unknown_opcode_stops(self) -> None:
        machine = Chip8()
        machine.load(word(0x8000))  # 8XY0 はまだ実装しない
        with self.assertRaises(UnknownOpcode) as caught:
            machine.cycle()
        self.assertEqual(caught.exception.opcode, 0x8000)
        self.assertTrue(machine.halted)


class InputTests(unittest.TestCase):
    def test_skip_if_key(self) -> None:
        machine = Chip8()
        machine.set_key(0xA, True)
        # LD V1, 0xA / SKP V1 / LD V2, 1 / LD V2, 2
        machine.load(word(0x610A) + word(0xE19E) + word(0x6201) + word(0x6202))
        machine.run(3)
        self.assertEqual(machine.v[2], 2)

        fresh = Chip8()
        # キーを押していない。SKP はスキップしないので LD V2,1 が実行され、次の LD V2,2 で上書きされる。
        # 押下時との差は、スキップしたとき V2 が 2 のまま、という一点で見る。
        fresh.load(word(0x610A) + word(0xE19E) + word(0x6201))
        fresh.run(3)
        self.assertEqual(fresh.v[2], 1)

    def test_skip_if_key_not_pressed(self) -> None:
        machine = Chip8()
        machine.load(word(0x610A) + word(0xE1A1) + word(0x6201) + word(0x6202))
        machine.run(3)
        self.assertEqual(machine.v[2], 2)


if __name__ == "__main__":
    unittest.main()
```

test\_boundaries.py — 教材用の境界テスト

```python
"""教材用の境界テスト。準備→操作→確認。"""
import unittest
from chip8.machine import Chip8, UnknownOpcode

class BoundaryTests(unittest.TestCase):
    def test_add_preserves_vf(self) -> None:
        m = Chip8()
        m.v[15] = 1
        m.load(bytes((0x61, 0xFF, 0x71, 0x02)))
        m.run(2)
        self.assertEqual((m.v[1], m.v[15]), (1, 1))

    def test_rows_are_independent(self) -> None:
        m = Chip8()
        m.display[0][0] = True
        self.assertFalse(m.display[1][0])

    def test_rom_bounds(self) -> None:
        for address in (-1, 4095):
            with self.subTest(address=address):
                with self.assertRaises(ValueError):
                    Chip8().load(b'\x01\x02', address)

    def test_fetch_bounds(self) -> None:
        m = Chip8()
        m.pc = 4095
        with self.assertRaises(UnknownOpcode):
            m.cycle()

    def test_empty_return(self) -> None:
        m = Chip8()
        m.load(bytes((0x00, 0xEE)))
        with self.assertRaises(RuntimeError):
            m.cycle()

    def test_stack_overflow(self) -> None:
        m = Chip8()
        m.load(bytes((0x22, 0x00)))  # 自分自身を16回呼ぶ
        m.run(16)
        self.assertEqual(m.sp, 16)
        with self.assertRaises(RuntimeError):
            m.cycle()

    def test_separate_timer(self) -> None:
        m = Chip8()
        m.load(bytes((0x60, 0x00)))
        m.delay, m.sound = 2, 1
        m.cycle()
        self.assertEqual(m.delay, 2)
        for _ in range(3):
            m.tick_timers()
        self.assertEqual((m.delay, m.sound), (0, 0))

    def test_bottom_clips(self) -> None:
        m = Chip8()
        m.memory[0x300:0x302] = bytes((0x80, 0x80))
        m.load(bytes((0x61, 0, 0x62, 31, 0xA3, 0, 0xD1, 0x22)))
        m.run(4)
        self.assertEqual(m.lit_pixels(), [(0, 31)])
```

**検証済み：21件のテストが成功。**顔の描画、加算、呼び出し、キー、メモリ境界、タイマを確認しています。

### 参照資料と利用条件

参照リポジトリのコミット `280e1ef393f88b59f4bbeb6eebd28c2db6c4f023` を基に構成（2026年10月7日確認）。Wikiのマイクロスタックマシンは別教材なので、CHIP-8の命令とは混ぜていません。

- [bluehive / my-CHIP8-em](https://github.com/bluehive/my-CHIP8-em)：README、machine.py、demo.py、tests
- [状態と描画の仕様](https://github.com/bluehive/my-CHIP8-em/blob/main/docs/chip8-part1-仕様.md)
- [命令セットの日本語訳](https://github.com/bluehive/my-CHIP8-em/blob/main/docs/CHIP-8-命令セット.md)（Matthew Mikolay原文に基づくCC BY-SA 4.0）
- [Matthew Mikolay：命令仕様](https://github.com/mattmikolay/chip-8/wiki/CHIP%E2%80%908-Instruction-Set)
- [Python 3.12公式チュートリアル](https://docs.python.org/ja/3.12/tutorial/)

転載したPythonコード：Copyright (c) 2026, 蒼蜂。BSD 2-Clause。再配布時も著作権表示・条件・免責を保持してください。教材の命令・仕様説明は上記文書を基に再構成したものです（改変：初学者向けの説明と練習を追加）。該当説明は[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)で提供します。

BSD 2-Clause 全文

```python
BSD 2-Clause License

Copyright (c) 2026, 蒼蜂

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

CHIP-8 × Python 学習ノート · 小さく書いて、ひとつずつ確かめる。
