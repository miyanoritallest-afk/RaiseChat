# RaiseChat 技術教科書
## 〜 自分で作ったアプリを自分で説明できるようになるために 〜

> この教科書は、RaiseChatを開発したあなた自身が「なぜこの技術を使ったのか」「他にどんな選択肢があったのか」「どんな問題をどう解決したのか」を自分の言葉で説明できるようになることを目的としています。
>
> 講師や採用担当者に説明するつもりで読んでみてください。

---

## 目次

1. [システム全体像を掴む](#1-システム全体像を掴む)
2. [フロントエンド技術](#2-フロントエンド技術)
3. [バックエンド技術](#3-バックエンド技術)
4. [データベース設計](#4-データベース設計)
5. [リアルタイム通信](#5-リアルタイム通信)
6. [認証・セキュリティ](#6-認証セキュリティ)
7. [インフラ・DevOps](#7-インフラdevops)
8. [テスト戦略](#8-テスト戦略)
9. [開発中に踏んだ落とし穴集](#9-開発中に踏んだ落とし穴集)
10. [問題集](#10-問題集)

---

# 1. システム全体像を掴む

## 1-1. RaiseChatはどんなアプリか

Slackを参考にした、ビジネスチャットツールです。単純なチャットではなく、以下の特徴を持ちます。

- **ワークスペース** → チームやプロジェクト単位の「箱」
- **チャンネル** → 話題別の「部屋」（#general, #devなど）
- **スレッド** → メッセージへの返信を、タイムラインを汚さずに展開できる
- **DM（ダイレクトメッセージ）** → 1対1またはグループの非公開会話

## 1-2. 全体のアーキテクチャ図

```
[ブラウザ]
    │
    │ HTTP（REST API）    WebSocket（Socket.io）
    ▼                         ▼
[ALB：Application Load Balancer]
    │
    ▼
[EC2 インスタンス]
    │
    ├── Nginx（リバースプロキシ）
    │       ├── /api/*  → NestJS（ポート4000）
    │       ├── /socket.io/* → NestJS Gateway（同じプロセス）
    │       └── /*      → Next.js（ポート3000）
    │
    └── 外部サービス連携
            ├── RDS（PostgreSQL 16）← Prismaを通じてアクセス
            └── S3（ファイルストレージ）

[GitHub]
    │ git push → CI/CD
    ▼
[GitHub Actions]
    ├── PRトリガー → 型チェック・Lint・テスト
    └── mainマージ → Dockerビルド → ECRプッシュ → EC2更新
```

### ポイント：「なぜNginxが必要か？」

フロントエンド（Next.js）とバックエンド（NestJS）は別々のプロセスとして動いています。外部からのリクエストは両方とも同じEC2の80番ポートに届きますが、**Nginx**がURLのパターンを見て「どちらに転送するか」を決めています。

```
ブラウザ: GET /api/auth/login   → Nginx → NestJS（4000）
ブラウザ: GET /                 → Nginx → Next.js（3000）
ブラウザ: WebSocket /socket.io/ → Nginx → NestJS Gateway（4000）
```

これを「**リバースプロキシ**」と呼びます。

---

# 2. フロントエンド技術

## 2-1. Next.js + TypeScript

### 何のために使っているか

Next.jsはReactをベースにしたフロントエンドフレームワークです。RaiseChatでは画面の描画・ページ遷移・APIとの通信を担当しています。

### Next.jsとReactの関係

```
React ← コンポーネントベースのUI構築ライブラリ
  │
Next.js ← Reactの上に乗っかる「フレームワーク」
  │         ルーティング・SSR・ビルド設定などを追加してくれる
  │
RaiseChat のフロントエンド
```

### なぜNext.jsを選んだか（競合との比較）

| 比較対象 | 特徴 | 採用しなかった理由 |
|---|---|---|
| **Next.js** ✅ | App Router・SSR・ファイルベースルーティング・業界標準 | **採用** |
| React（単体） | UIライブラリ。ルーティングは自前で追加が必要 | ルーティング設定が煩雑になる |
| Vite + React | 高速な開発サーバー。SPA向き | SSRが使えない。ルーティングも別途設定が必要 |
| Vue.js / Nuxt | Reactとは別の思想のフレームワーク | 求人市場でのReact需要が高い。Reactを学びたかった |
| Svelte / SvelteKit | コンパイル型。軽量だが採用事例が少ない | 学習コストに対してポートフォリオ効果が低い |

**選んだ理由のポイント**：Slack・Discord・Teams、いずれもReact系を採用しており、チャットアプリのフロントエンドとして業界標準と判断しました。

### TypeScriptとは

JavaScriptに「型」を追加した言語です。

```typescript
// JavaScript（型なし）
function greet(name) {
  return "こんにちは、" + name;
}
greet(123); // 数字を渡してもエラーにならない → バグが実行時に発覚

// TypeScript（型あり）
function greet(name: string): string {
  return "こんにちは、" + name;
}
greet(123); // ← コンパイル時にエラー！ 早期発見できる
```

RaiseChatではフロントエンド（Next.js）もバックエンド（NestJS）も両方TypeScriptを使っています。これにより「言語を切り替える必要がない」というメリットがあります。

---

## 2-2. Tailwind CSS

### 何のために使っているか

UIのスタイル（見た目）をつけるためのCSSフレームワークです。

### 普通のCSSとの違い

```html
<!-- 普通のCSS（別ファイルにクラスを定義） -->
<button class="submit-button">送信</button>
<!-- button.css: .submit-button { background: blue; color: white; padding: 8px; ... } -->

<!-- Tailwind CSS（クラス名に直接スタイルを書く） -->
<button class="bg-blue-500 text-white px-4 py-2 rounded">送信</button>
```

Tailwindでは`bg-blue-500`（青背景）、`text-white`（白文字）、`px-4`（横パディング）のように、あらかじめ用意されたクラス名を組み合わせてスタイルを表現します。

### 競合との比較

| フレームワーク | 特徴 |
|---|---|
| **Tailwind CSS** ✅ | ユーティリティクラス。カスタマイズ自由度が高い |
| Bootstrap | 古くからある。デフォルトデザインがある程度決まっている |
| Material UI (MUI) | GoogleのMaterial Designに基づくコンポーネントライブラリ |
| CSS Modules | コンポーネントごとにCSSファイルを作る。スコープが分離される |

---

## 2-3. shadcn/ui

### 何のために使っているか

Button・Input・Dialogなどの共通UIコンポーネントを提供するライブラリです。

### 他のコンポーネントライブラリとの大きな違い

```
普通のコンポーネントライブラリ（例：MUI）：
  npm install → node_modulesの中に入る → カスタマイズが難しい

shadcn/ui：
  npx shadcn add button → src/components/ui/button.tsx が自分のリポジトリに生成される
                         → ソースコードが手元にあるので自由に改変できる
```

「インストールするライブラリ」ではなく「コードをコピーしてくるツール」という感覚に近いです。

### なぜ採用したか

- Tailwind CSSの上に乗っているため、デザインの一貫性が保てる
- `@base-ui/react`（Radix UI後継）をベースにしており、アクセシビリティが標準対応
- Vercel公式が推奨するデファクトスタンダード

---

## 2-4. Zustand（状態管理）

### 「状態管理」とは何か

Webアプリには「今どのユーザーがログインしているか」「チャンネルの一覧」「未読通知数」など、複数のコンポーネントで共有したいデータがあります。これを**グローバルな状態**といいます。

```
問題：コンポーネントAで取得したデータをコンポーネントBでも使いたい

         App
        /   \
       A     B
      / \
    A1   A2

A1 → A2 にデータを渡すのは簡単（親から子へpropsを渡す）
A1 → B  にデータを渡すのは大変（Appを経由する必要がある）
```

この問題を解決するのが「状態管理」です。

### なぜZustandを選んだか（競合との比較）

| ライブラリ | 特徴 | RaiseChatでの判断 |
|---|---|---|
| **Zustand** ✅ | シンプル・ボイラープレートが少ない | **採用** |
| React Context API | React標準。複雑な状態では再レンダリングが多い | 状態が増えるとProviderのネストが深くなる |
| Redux / Redux Toolkit | 大規模向け。学習コストが高い | 個人開発には過剰 |
| Jotai | Atom単位の管理。柔軟 | Zustandの方がシンプルで十分 |
| Recoil（Meta製） | Atom / Selector パターン | Meta社がサポート縮小傾向 |

### RaiseChatでのZustandの使い方

```typescript
// stores/message.store.ts（イメージ）
const useMessageStore = create<MessageState>()((set, get) => ({
  messages: [],
  addMessage: (msg) => set((state) => ({
    messages: [msg, ...state.messages]
  })),
}));

// コンポーネントから使う
const messages = useMessageStore((state) => state.messages);
const addMessage = useMessageStore((state) => state.addMessage);
```

**重要なポイント**：useEffectの中でZustandの値を使いたいが、依存配列に入れると無限ループになる場合は`getState()`を使います（devlog #50参照）。

```typescript
// NG: messages を依存配列に入れると再レンダリングが無限に起きる
useEffect(() => { /* messages を使う処理 */ }, [messages]);

// OK: getState() でその時点の値を取得する（依存配列に入れない）
useEffect(() => {
  const { messages } = useMessageStore.getState();
  /* messages を使う処理 */
}, [channelId]); // 依存はchannelIdだけ
```

---

## 2-5. react-hook-form + zod（フォームバリデーション）

### 何のために使っているか

ログイン・新規登録・チャンネル作成など、ユーザーが入力フォームに値を入力する際のバリデーション（入力値の検証）に使っています。

### なぜこの組み合わせを使うのか

```typescript
// zodでバリデーションルールを定義
const loginSchema = z.object({
  username: z.string().min(3, "3文字以上で入力してください"),
  password: z.string().min(8, "8文字以上で入力してください"),
});

// react-hook-formでフォームと接続
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(loginSchema), // zodのルールを使う
});
```

**なぜバニラのHTMLフォームではないか**：
- 入力のたびに再レンダリングしない（パフォーマンスが良い）
- エラー表示・送信制御・バリデーションを一元管理できる
- TypeScriptの型補完が効く

---

## 2-6. framer-motion（アニメーション）

### 何のために使っているか

UIアニメーションのためのライブラリです。RaiseChatでは2箇所に絞って使っています：

1. 新着メッセージが届いた時のフェードイン（`opacity: 0→1, y: 6→0`）
2. チャンネル切り替え時の画面遷移（`AnimatePresence`）

### なぜframer-motionか

```
CSS アニメーション（キーフレーム）
  → シンプルなアニメーションには十分
  → コンポーネントのマウント/アンマウント時の制御が難しい

framer-motion
  → ReactコンポーネントとしてアニメーションをJSX内で書ける
  → AnimatePresence でマウント/アンマウント時のアニメーションが得意
```

---

## 2-7. @dnd-kit（ドラッグ&ドロップ）

### 何のために使っているか

サイドバーのチャンネル一覧・DM一覧の並び替えに使っています。

### なぜ@dnd-kitを選んだか

| ライブラリ | 特徴 |
|---|---|
| **@dnd-kit** ✅ | PointerEventsベース。タッチデバイス対応。アクセシビリティ対応 |
| HTML5 Drag API | ブラウザ標準。タッチ非対応。スクロールコンテナとの相性が悪い |
| react-beautiful-dnd | 人気だが開発停止傾向 |

**重要な設定**：`activationConstraint: { distance: 5 }` を設定することで、「5px以上動かした時だけドラッグ開始」となり、通常のクリックでドラッグが誤発火しないようになっています。

---

# 3. バックエンド技術

## 3-1. NestJS

### 何のために使っているか

APIサーバーのフレームワークです。クライアント（ブラウザ）からのHTTPリクエストを受け取り、データベースを操作して結果を返します。

### なぜNestJSを選んだか（Expressとの比較）

```
Express（競合）：
  ─────────────────────────────────────────
  メリット: 自由度が高い、シンプル
  デメリット: 設計が開発者によってバラバラになりやすい
            「どこに何を書くか」がフレームワークから強制されない

NestJS（採用）：
  ─────────────────────────────────────────
  メリット: Controller・Service・Repositoryの三層構造が強制される
           TypeScriptファースト（型安全）
           Socket.ioを公式サポート
           Angularライクで大規模開発にも通用する
  デメリット: 学習コストが高い。Expressより記述量が多い
```

### 三層構造（Controller / Service / Repository）

これはNestJSの最重要概念です。

```
HTTPリクエスト
      │
      ▼
┌─────────────────────────────────────────────┐
│ Controller                                   │
│ 役割：URLを受け取る・バリデーション・レスポンス整形│
│ 例：POST /api/workspaces/:id/channels        │
└─────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────┐
│ Service                                      │
│ 役割：ビジネスロジック（判断・計算・制御）       │
│ 例：「このユーザーはチャンネルを作れる権限か？」  │
└─────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────┐
│ Repository                                   │
│ 役割：データベースへの読み書き                 │
│ 例：`prisma.channel.create({ ... })`         │
└─────────────────────────────────────────────┘
      │
      ▼
PostgreSQL（データベース）
```

**なぜ分けるのか**：

```
もし分けなかったら（全部Controllerに書くと）：

POST /channels {
  // バリデーション
  if (!name) return 400;
  
  // 権限チェック
  const member = await db.workspaceMembers.find(userId, wsId);
  if (!member) return 403;
  
  // DBに保存
  const channel = await db.channels.create({ name, wsId });
  
  // ほかのDBにも保存
  await db.channelMembers.create({ channelId: channel.id, userId });
  
  return channel;
}
// → 1つのControllerが何でもやるため、変更時の影響範囲が大きくなる
// → テストが書きにくい（DBなしでテストできない）
```

---

## 3-2. Prisma（ORM）

### ORMとは何か

ORM（Object-Relational Mapping）とは、データベースのテーブルをプログラムのオブジェクトとして扱えるようにするライブラリです。

```sql
-- 生のSQL
SELECT * FROM channels WHERE workspace_id = 'xxx' AND is_private = false;

-- Prisma（TypeScriptで書ける）
const channels = await prisma.channel.findMany({
  where: { workspaceId: 'xxx', isPrivate: false }
});
// → channels は TypeScript の型が付いた配列として返ってくる
```

### なぜPrismaを選んだか（競合との比較）

| ORM | 特徴 |
|---|---|
| **Prisma** ✅ | TypeScript型補完が強力。`schema.prisma`でスキーマ管理 |
| TypeORM | NestJSとの親和性が高い。デコレータベース |
| Sequelize | JavaScriptで長い歴史。TypeScript対応は後付け |
| Drizzle | 軽量・高速。型安全だがまだ新しい |
| 生SQL (pg) | 最大の制御権。タイポやSQL構文ミスが実行時まで分からない |

**Prismaの重要な使い方：`$transaction`**

```typescript
// トランザクションを使わない場合のリスク
async createWorkspace(name: string, userId: string) {
  const workspace = await prisma.workspace.create({ data: { name } });
  // ← ここで障害が起きたら？
  // ワークスペースは作成されたが、#general チャンネルがない状態になってしまう！
  await prisma.channel.create({ data: { name: 'general', workspaceId: workspace.id } });
}

// トランザクションを使う場合
async createWorkspace(name: string, userId: string) {
  return prisma.$transaction(async (tx) => {
    const workspace = await tx.workspace.create({ data: { name } });
    await tx.channel.create({ data: { name: 'general', workspaceId: workspace.id } });
    // どちらかが失敗したら両方ロールバックされる（原子性）
    return workspace;
  });
}
```

### N+1問題とその対策

**N+1問題**とは、「1件取得したら関連データをN件分追加でクエリする」問題です。

```typescript
// NG: N+1が発生する
const channels = await prisma.channel.findMany(); // 1クエリ
for (const ch of channels) {
  const count = await prisma.channelMember.count({   // N クエリ（チャンネル数分）
    where: { channelId: ch.id }
  });
  ch.memberCount = count;
}
// 10チャンネルあったら → 1 + 10 = 11クエリ発行

// OK: Prismaの select + _count で1クエリ
const channels = await prisma.channel.findMany({
  select: {
    id: true,
    name: true,
    _count: { select: { members: true } },  // ← JOINで一緒に取得
  }
});
// → 1クエリで済む
```

---

## 3-3. JWT認証（JSON Web Token）

### 認証の仕組み

```
1. ログイン（一度だけ）
   ブラウザ → POST /api/auth/login { username, password }
   サーバー → パスワードをbcryptで検証 → JWTトークンを返す
   ブラウザ → トークンをlocalStorageに保存

2. 認証が必要なリクエスト（毎回）
   ブラウザ → Authorization: Bearer <token>  ← リクエストヘッダーに付ける
   サーバー → JwtGuardがトークンを検証 → OK → リクエスト処理
```

### JWTの構造

JWTは`.`で区切られた3つの部分からなります：

```
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOiJjbHhxXy4uLiJ9.abc123
───────────────────  ───────────────────────────────  ──────
    ヘッダー              ペイロード（中身）           署名
  （アルゴリズム）     （userId, 有効期限など）     （改ざん検知）
```

ペイロードはBase64エンコードされているだけで**暗号化ではありません**。誰でもデコードできます。しかし**署名**があるため、中身を改ざんされると検証が失敗します。

### bcryptとは

パスワードをDBに平文（生の文字列）で保存するのは危険です。DBが流出した際に全員のパスワードが漏れます。bcryptは「ハッシュ関数」を使い、パスワードを元に戻せない形に変換して保存します。

```
平文: "mypassword123"
      ↓ bcrypt.hash()
DB保存: "$2b$10$KzKjXXXXXXXXXXXXXXXX..."  ← 元のパスワードには戻せない

ログイン検証: bcrypt.compare("mypassword123", "$2b$10$KzK...") → true/false
```

### RaiseChatでの設計判断

**アクセストークンのみ（リフレッシュトークンなし）を採用した理由**：

本来のセキュリティベストプラクティスはこうです：
```
アクセストークン（有効期限15分）← 短命・漏れても被害が小さい
         +
リフレッシュトークン（有効期限30日）← 長命・新しいアクセストークンを発行
```

しかしリフレッシュトークンを実装するには、RefreshTokenテーブル・`/auth/refresh`エンドポイント・ローテーション処理・Redis（ブラックリスト管理）が必要です。学習目的のフェーズ1では「JWT認証の基本を正しく実装する」ことを優先し、アクセストークンのみ（有効期限7日）としました。

---

## 3-4. Guards（認可ガード）

### 認証 vs 認可

```
認証（Authentication）：「あなたは誰ですか？」
  → JwtAuthGuard が担当
  → トークンが有効なら「このユーザーだ」とわかる

認可（Authorization）：「あなたはこれをしていいですか？」
  → WorkspaceMemberGuard / ChannelMemberGuard などが担当
  → 「このユーザーはこのワークスペースのメンバーか？」を確認
```

### RaiseChatのガード構成

```
@UseGuards(JwtAuthGuard, WorkspaceMemberGuard, ChannelMemberGuard)
                │                   │                  │
                │                   │                  └ チャンネルのメンバーか？
                │                   └ ワークスペースのメンバーか？
                └ JWTが有効か？

3つ全部通過した場合のみ、Controllerのメソッドが実行される
```

---

## 3-5. Swagger（APIドキュメント）

### 何のために使うか

バックエンドが「どんなAPIを持っているか」をドキュメント化し、ブラウザ上で試せるUIを提供します。

本番URL: `http://raisechat-alb-1383858774.ap-northeast-1.elb.amazonaws.com/api/docs`

### なぜSwaggerを本番でも公開しているか

ポートフォリオ用途では、採用担当者や講師がAPIの仕様を直接確認できることが重要です。通常、セキュリティ上の理由で本番Swaggerを非公開にする場合もありますが、RaiseChatでは可視性を優先しました。

---

## 3-6. Sentry（エラートラッキング）

### 何のために使うか

本番環境でエラーが起きた時、Sentryが自動で通知してくれます。

```
ユーザーがアプリを使う
    ↓
バックエンドで予期しないエラーが発生
    ↓
AllExceptionsFilter が捕捉
    ↓
Sentry.captureException() を呼ぶ
    ↓
Sentryのダッシュボードに通知が届く
    ↓
エラーの詳細（スタックトレース・ユーザー情報）を確認できる
```

**注意**：4xx系（クライアントのミス）や既知のPrismaエラー（P2002：重複、P2025：未存在）はSentryに送りません。「想定外のエラー」だけを送ることで、ノイズを減らしています。

---

# 4. データベース設計

## 4-1. なぜPostgreSQLを選んだか

### RDBとNoSQLの比較

```
RDB（PostgreSQL など）：
  テーブルとテーブルが「関係（リレーション）」を持つ
  → ユーザー、ワークスペース、チャンネル、メッセージが複雑に関連するRaiseChatに適している

NoSQL（MongoDB・Firestore など）：
  柔軟なデータ構造。スキーマレス。
  → SNSのフィード（非常に大量のデータ・高速読み取り）などに適している
```

チャットアプリはユーザーとワークスペース、ワークスペースとチャンネル、チャンネルとメッセージがすべてリレーションを持っています。このような「データ同士が複雑に絡み合う」場合はRDBが適しています。

## 4-2. テーブル設計のポイント

### メッセージとスレッドの設計（自己参照）

```
messages テーブル
┌────────┬───────────┬──────────────────────┬────────────┐
│ id     │ content   │ thread_id            │ channel_id │
├────────┼───────────┼──────────────────────┼────────────┤
│ msg-1  │ "今日の予定" │ NULL （親メッセージ） │ ch-1       │
│ msg-2  │ "10時から" │ msg-1 （返信）        │ ch-1       │
│ msg-3  │ "了解です"  │ msg-1 （返信）        │ ch-1       │
└────────┴───────────┴──────────────────────┴────────────┘

thread_id → messages.id への自己参照（同じテーブルを参照）
```

**なぜthreadsテーブルを別に作らなかったか**：テーブルを増やすほど管理が複雑になります。「親メッセージ」と「返信メッセージ」は本質的に同じものなので、同じテーブルで管理する方がシンプルです。

### カーソルベースページネーション

チャットアプリの「上スクロールで過去メッセージを読み込む」はどう実装するか？

```
❌ ページ番号方式の問題：
  ページ1: メッセージ1〜10
  ページ2: メッセージ11〜20
  
  → リアルタイムでメッセージが追加されると...
  → 「ページ1」と「ページ2」の境目がずれてしまう！

✅ カーソルベース方式（RaiseChatの採用方法）：
  最初: 最新50件を取得（IDで並び替え）
  もっと見る: 「今表示している一番古いメッセージのID」を起点に、さらに過去50件を取得
  → リアルタイム追加があっても「起点」がずれない！
```

**実装のテクニック（limit+1件取得）**：

```typescript
const messages = await prisma.message.findMany({
  take: limit + 1,  // 51件取得（50件表示したい場合）
  cursor: cursor ? { id: cursor } : undefined,
});

const hasMore = messages.length > limit;  // 51件返ってきたら「まだある」
if (hasMore) messages.pop();  // 51件目は捨てる
return { messages, hasMore };
```

これにより「総件数のCOUNTクエリを別途発行する必要がない」という効率的な実装になっています。

### ソフトデリート

メッセージを「削除」しても、実際にはDBから消しません。

```
❌ 物理削除（DELETE）の問題：
  → 「このメッセージは削除されました」という表示ができない（Slackと同じUX）
  → スレッドの親メッセージが消えると、返信との整合性が壊れる

✅ ソフトデリート（RaiseChatの採用方法）：
  deleted_at カラムに削除日時をセット
  → deleted_at IS NOT NULL のメッセージは「削除済み」として扱う
  → DBにはデータが残るので、将来の復元対応もできる
```

### S3キーをDBに保存し、署名付きURLは都度生成

```
❌ 署名付きURLをそのままDBに保存する問題：
  → 署名付きURLには有効期限（1時間）がある
  → 期限切れ後、DBの値をそのまま使っても画像が見えない

✅ RaiseChatの採用方法：
  DB保存: s3Key = "workspace-id/uuid.jpg"  ← S3内のパス（永続）
  
  レスポンス時:
  fileUrl = await getSignedUrl(s3, new GetObjectCommand({ Key: s3Key }), { expiresIn: 3600 })
  // ← 毎回1時間有効のURLを生成して返す
```

---

# 5. リアルタイム通信

## 5-1. なぜWebSocketが必要か

```
HTTPの「問題」：クライアントが聞いた時だけサーバーが答える（リクエスト・レスポンス）

  ブラウザ → 「新着メッセージある？」  → サーバー
  ブラウザ ←「あります：[msg-1]」     ← サーバー
  
  → 毎秒ポーリングしないと新着に気づけない → 非効率

WebSocketの「解決策」：一度接続したらサーバーからプッシュできる

  ブラウザ ↔ サーバー（常時接続）
  
  別ユーザーがメッセージ送信
  → サーバーが全接続クライアントに「新着メッセージが来たよ！」を送る
  → リアルタイムに画面が更新される
```

## 5-2. Socket.io

### 生のWebSocketとの違い

```
生のWebSocket：
  → 再接続は自前実装が必要
  → ルーム機能はない
  → フォールバック（WebSocketが使えない環境）はない

Socket.io（採用）：
  → 自動再接続が標準搭載
  → ルーム機能が標準搭載（Slackのチャンネルに完全に対応！）
  → WebSocketが使えない場合はHTTPポーリングにフォールバック
```

### ルーム設計

```
接続時に参加するルーム：
  user:{userId}           ← 自分だけへの通知
  workspace:{workspaceId} ← ワークスペース全体の通知（オンライン状態など）

チャンネル入室時：
  channel:{channelId}     ← そのチャンネルのメッセージ

DM入室時：
  dm:{dmRoomId}           ← そのDMのメッセージ
```

### メッセージ送信のフロー

```
1. クライアントA が REST API で POST /messages { content: "こんにちは" }

2. MessagesService.create() がDBに保存

3. GatewayService が Socket.io に emit:
   server.to(`channel:${channelId}`).emit('message:received', savedMessage)

4. channel:{channelId} ルームに参加している全クライアントに届く
   → クライアントA・B・Cの画面にリアルタイムで「こんにちは」が表示される
```

**なぜメッセージ送信はRESTで、配信はSocket.ioか**：

送信（ブラウザ→サーバー）はHTTPで十分です。しかし配信（サーバー→全クライアント）はHTTPでは実現できません。HTTPはクライアントからリクエストがないとサーバーから送れないからです。

### タイピングインジケーターの設計

「〇〇さんが入力中...」の表示です。

```
❌ DBに保存する方法の問題：
  → DBアクセスに数十〜数百msかかる
  → 「入力中」表示が遅延してUXが悪化

✅ RaiseChatの採用方法：
  クライアントが typing:start を emit
  → サーバーはDBアクセスなしで同ルームの全員に即転送
  → 超低レイテンシ

  2秒間入力がなければ typing:stop を自動送信（フロントエンドのdebounce処理）
  → 「ずっと入力中」になるバグを防ぐ
```

---

# 6. 認証・セキュリティ

## 6-1. IDOR脆弱性とその対策

RaiseChatの開発で最も繰り返し学んだセキュリティ問題です。

### IDOR（Insecure Direct Object Reference）とは

URLにあるIDを操作して、本来アクセスできないリソースにアクセスする攻撃です。

```
【攻撃シナリオ】
攻撃者（ワークスペースAのメンバー）が以下のリクエストを送る：

DELETE /workspaces/workspace-A-id/channels/channel-B-id
                   ↑これは本物               ↑これは別のWSのID

もし実装が:
  ChannelService.delete(channelId) ← channelIdだけで削除していたら？
  
  → ワークスペースBのチャンネルを削除できてしまう！
```

### RaiseChatの2層防御

```
Layer 1: Guard（メンバーシップの確認）
  WorkspaceMemberGuard → ワークスペースAのメンバーか？ OK ✅

Layer 2: Service/Repository（親子関係の確認）
  channel.workspaceId !== workspaceId の場合 → 404を返す
  ↑ URLパラメータを使わず、DBから取得したworkspaceIdを使う！
```

### なぜ403ではなく404を返すか

```
403 Forbidden：「あなたにはアクセス権限がない」
  → 「このチャンネルIDは存在するが、あなたが見られない」という情報が漏れる
  → 攻撃者がチャンネルIDの「存在確認」に使える

404 Not Found：「そんなリソースは見つからない」
  → 「存在するかどうか」も教えない
  → 攻撃者が確認できる情報が減る（セキュリティ向上）
```

### 繰り返したミスのパターン

```
❌ URLパラメータ（攻撃者が操作できる）を権限チェックに使う

  // NG: wsId は URL から来る値。攻撃者が自分のWSのIDを入れれば isOwner が true になる
  const isOwner = await workspacesRepo.isOwner(userId, wsId); // wsId = URLパラメータ

✅ DBから辿ったリソースの実際の親IDを使う

  // OK: DBから message を取得して、そのchannelからworkspaceIdを取得
  const message = await messagesRepo.findById(messageId);
  const channel = await channelsRepo.findById(message.channelId);
  const isOwner = await workspacesRepo.isOwner(userId, channel.workspaceId);
```

## 6-2. ファイルアップロードのセキュリティ

```
攻撃: .exe を「image/jpeg」と偽ってアップロード

対策1: MIMEタイプの許可リスト（Multer）
  → image/jpeg, png, gif, webp, video/mp4, webm のみ受付
  → しかし Content-Type ヘッダーはクライアントが自由に設定できる！

対策2: マジックバイト検証（自前実装）
  → ファイルの先頭数バイトを読んで、実際のファイル形式を確認
  → JPEG は先頭が FF D8 FF から始まる（これがマジックバイト）
  → .exe を .jpg にリネームしてもマジックバイトが違うので検出できる

対策3: ファイルサイズ制限
  → 画像: 10MB, 動画: 100MB

対策4: S3キーの検証
  → s3Key.startsWith(`${channel.workspaceId}/`) で同一WSのファイルか確認
```

## 6-3. ユーザー列挙攻撃への対策

ログイン失敗時のエラーメッセージの設計：

```
❌ 情報を分けてしまう（攻撃者に有利）：
  → "このユーザー名は存在しません"
  → "パスワードが間違っています"
  
  攻撃者がユーザー名を片っ端から試して「存在確認」できてしまう

✅ RaiseChatの採用方法（どちらも同じメッセージ）：
  → "ユーザー名またはパスワードが正しくありません"
  
  → ユーザー名の存在確認ができない（ユーザー列挙攻撃を防ぐ）
```

---

# 7. インフラ・DevOps

## 7-1. Docker

### 何のために使っているか

「どんな環境でも同じように動く」ことを保証するコンテナ技術です。

```
Dockerなし：
  「自分のPCでは動くのに…」問題が発生
  → 依存ライブラリのバージョンが違う
  → OSの設定が違う

Dockerあり：
  Dockerfile に「この環境で動く」設定を書く
  → 誰がどのPCで実行しても同じ環境でアプリが動く
  → `docker-compose up` 1コマンドで全部起動
```

### マルチステージビルド（本番用Dockerfile）

```dockerfile
# ステージ1: ビルド用（TypeScriptをJavaScriptにコンパイル）
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json ./
RUN npm ci
COPY . .
RUN npm run build  # TypeScript → JavaScript

# ステージ2: 実行用（ビルドツールを除いた軽量イメージ）
FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/dist ./dist  # コンパイル済みJSだけコピー
RUN npm ci --omit=dev  # devDependenciesを除外（本番不要）
CMD ["node", "dist/main"]
```

**なぜ分けるか**：TypeScriptコンパイラやPrisma CLIはビルド時だけ必要です。本番イメージにこれらを含めると、イメージサイズが大きくなり、攻撃対象も増えます。

---

## 7-2. Terraform（Infrastructure as Code）

### IaCとは何か

インフラ（サーバー・ネットワーク・データベースなど）を「コード」で定義・管理する手法です。

```
従来のインフラ管理：
  AWSのWebコンソールを手動でポチポチ
  → 「何を設定したか」が記録に残らない
  → 同じ環境を再現しにくい
  → チームで共有しにくい

IaC（Terraform）：
  .tf ファイルに「EC2インスタンス、ALB、RDS」などを定義
  → git で管理できる
  → `terraform apply` 1コマンドで同じ環境を何度でも再現できる
  → チームで共有・レビューできる
```

### Terraformの基本概念

```hcl
# EC2インスタンスを定義する例
resource "aws_instance" "app" {
  ami           = "ami-0abcdef1234567890"  # Amazon Linux 2023
  instance_type = "t3.small"
  
  tags = {
    Name = "raisechat-app"
  }
}

# RDSデータベースを定義する例
resource "aws_db_instance" "main" {
  engine         = "postgres"
  engine_version = "16"
  instance_class = "db.t3.micro"
  # ...
}
```

`terraform apply` するとAWS上にこれらのリソースが実際に作成されます。

### 競合との比較

| ツール | 特徴 |
|---|---|
| **Terraform** ✅ | マルチクラウド対応。ステートファイルで現在の状態を管理 |
| AWS CloudFormation | AWS専用。JSONかYAMLで書く |
| AWS CDK | TypeScriptでインフラを書ける（AWS専用） |
| Pulumi | TypeScript/Python等でインフラを書ける（マルチクラウド） |

---

## 7-3. GitHub Actions（CI/CD）

### CI/CDとは

```
CI（継続的インテグレーション）：
  コードをプッシュするたびに自動でテストを実行
  → バグが入り込んでいないか自動確認

CD（継続的デリバリー/デプロイ）：
  mainブランチにマージされたら自動でデプロイ
  → 手動デプロイのミスをなくす
```

### RaiseChatのCI/CD構成

```
PRを作成・更新したとき（ci.yml）：
  └── 型チェック（tsc --noEmit）
  └── Lint（ESLint）
  └── 単体テスト（Jest / Vitest）
  ↑ ここで問題があればマージできない（品質ゲート）

mainにマージしたとき（deploy.yml）：
  └── Dockerイメージをビルド
  └── ECR（AWS のコンテナレジストリ）にプッシュ
  └── EC2に新しいイメージをデプロイ（SSM SendCommand）

毎日深夜（nightly.yml）：
  └── 結合テスト（実DB使用）
  └── E2E テスト（Playwright）
  └── パフォーマンステスト（k6）
```

### OIDC認証（AWSアクセスキー不要）

```
従来の方法：
  → GitHub SecretsにAWSのアクセスキーを保存
  → アクセスキーが漏れたら AWS への完全アクセスが可能に（危険）

OIDC認証（採用）：
  → GitHub Actions が IAM ロールを一時的に借りる仕組み
  → アクセスキーが存在しない → 漏洩リスクがない
  → ロールにできる操作を限定できる（最小権限の原則）
```

### SSM Session Manager

```
従来のEC2アクセス：
  → SSHキーペア（.pemファイル）を管理する必要がある
  → キーが漏れたらEC2に不正アクセスされる

SSM Session Manager（採用）：
  → SSHキーなしでEC2のターミナルに接続できる
  → IAM権限でアクセス制御（キー管理不要）
  → 接続ログが自動でCloudWatchに記録される
```

---

## 7-4. AWS構成全体

```
インターネット
    │
    ▼
[ALB: Application Load Balancer]  ← HTTPS対応・負荷分散・ヘルスチェック
    │
    ▼
[EC2: t3.small]  ← アプリサーバー（Next.js + NestJS + Nginx）
    │
    ├──→ [RDS: PostgreSQL 16 db.t3.micro]  ← データベース
    │
    └──→ [S3]  ← ファイルストレージ
          ├── raisechat-uploads        ← ユーザーのアップロードファイル
          └── raisechat-terraform-state ← Terraformの状態ファイル

[ECR]  ← Dockerイメージのレジストリ（GitHubActionsがここにpush）
```

### なぜVercel + Renderではなく AWSか

```
Vercel + Render の場合：
  メリット: 無料枠あり。デプロイが git push だけで完結
  デメリット: Terraformで管理できるリソースが少ない
            → 「IaCでインフラ管理できる」というポートフォリオ効果が薄い
            Socket.io のWebSocketが サーバーレス（Vercel Functions）と相性が悪い

AWS の場合（採用）：
  メリット: Terraformで全リソースをコード管理できる
           EC2 + ALB でWebSocket（Socket.io）が安定動作
           採用担当者へのアピール効果が大きい
  デメリット: 月約3,000〜6,000円の費用がかかる
```

---

# 8. テスト戦略

## 8-1. テストの種類

```
テストピラミッド：

         ╱E2E╲          ← 数が少ない・遅い・高コスト
        ╱──────╲         （ブラウザを実際に動かす）
       ╱ 結合テスト╲
      ╱────────────╲      ← 中間
     ╱  単体テスト   ╲
    ╱────────────────╲    ← 数が多い・速い・低コスト
                          （部品単体のテスト）
```

## 8-2. RaiseChatのテスト構成

### 単体テスト（Jest）

個々のServiceクラスをテストします。Repositoryはモック（偽物）に置き換えます。

```typescript
// auth.service.spec.ts（イメージ）
describe('AuthService', () => {
  it('正しいパスワードでログインできる', async () => {
    mockAuthRepo.findByUsername.mockResolvedValue({
      username: 'testuser',
      passwordHash: await bcrypt.hash('password123', 10),
    });
    
    const result = await authService.login('testuser', 'password123');
    expect(result.accessToken).toBeDefined();
  });
});
```

### 結合テスト（Jest + supertest + 実DB）

**なぜ実DBを使うのか**：

```
RaiseChatで発見したIDOR脆弱性のパターン：
  Guard はパスする（WorkspaceMemberGuard OK）
  しかし Service の where 条件で チャンネルがWSに属するか確認していなかった

モックテストでは：
  Repository がモックなので「DBを通したリレーション検証」ができない
  → IDOR が検出できない

実DBテストでは：
  HTTP リクエスト → Guard → Service → Repository → 実際のDB
  → 「別WSのチャンネルを操作できる」かどうかを実際に確認できる
```

### E2Eテスト（Playwright）

ブラウザを実際に操作するテストです。

**2ブラウザコンテキスト方式**（Socket.ioのリアルタイム通信を検証）：

```typescript
// リアルタイム通信のE2Eテスト（イメージ）
const userAContext = await browser.newContext();
const userBContext = await browser.newContext();

const pageA = await userAContext.newPage();
const pageB = await userBContext.newPage();

// ユーザーAがメッセージを送信
await pageA.fill('[data-testid="message-input"]', 'こんにちは');
await pageA.press('[data-testid="message-input"]', 'Enter');

// ユーザーBの画面に届いているか確認
await expect(pageB.locator('text=こんにちは')).toBeVisible({ timeout: 5000 });
```

### パフォーマンステスト（k6）

複数の仮想ユーザーが同時にアクセスした場合の負荷テストです。

```javascript
// k6 smoke test（イメージ）
export function setup() {
  // 1回だけ実行: ユーザー作成・トークン取得
  return { token, channelId };
}

export default function(data) {
  // 5VUが並行してメッセージを送信
  const res = http.post('/api/messages', { content: 'test' }, {
    headers: { Authorization: `Bearer ${data.token}` }
  });
  check(res, { 'status is 201': (r) => r.status === 201 });
}
```

### CI/CDでのテスト実行戦略

```
PR時（5分以内でフィードバック）：
  └── 型チェック・Lint・単体テスト のみ
  
  → 「毎回のPRで素早くフィードバック」を優先

毎日深夜（nightly）：
  └── 結合テスト・E2E・パフォーマンステスト
  
  → 「時間がかかるテスト」を深夜にまとめて実行
  → mainブランチの品質を毎日確認
```

---

# 9. 開発中に踏んだ落とし穴集

このプロジェクトで実際に発生したバグと、その解決方法のまとめです。

## 落とし穴 #1: Prismaキャッシュ問題

**状況**：`schema.prisma`に`dmRoomId`カラムを追加して`prisma generate`を実行したが、TypeScriptが古い型を参照し続けた。

**原因**：monorepoでは`prisma generate`の出力先（ルートの`node_modules`）と、バックエンドのサービスが参照する`apps/backend/node_modules`が異なる場合がある。

**解決策**：
```bash
# 古いキャッシュを削除
rm -rf apps/backend/node_modules/.prisma
rm -rf apps/backend/node_modules/@prisma/client

# 再生成
prisma generate
```

**教訓**：スキーマ変更後に型エラーがない場合でも、古いキャッシュが残っている可能性を疑う。

---

## 落とし穴 #2: useEffectの依存配列と無限ループ

**状況**：`useSocket.ts`で`messages`を依存配列に入れたところ、メッセージ受信のたびにSocket.ioのルーム再参加が起きた。

**問題の連鎖**：
```
メッセージ受信 → messages配列更新 → useEffect発火 → ルーム再参加
                                          ↑
                              → メッセージ受信 → 以下繰り返し
```

**解決策**：`useMessageStore.getState()`を使って、依存配列に`messages`を入れない。

**教訓**：Zustandの`getState()`はuseEffectのクロージャ問題を回避するための重要なパターン。

---

## 落とし穴 #3: 204 No ContentとJSON解析エラー

**状況**：メッセージ削除のE2Eテストが通らなかった。

**問題の連鎖**（3つの独立した問題が重なった）：

1. `DELETE`エンドポイントが204 No Content（ボディなし）を返すのに、フロントエンドが常に`response.json()`を呼んでいた → `SyntaxError` → `catch({})`で握りつぶし
2. RESTの削除エンドポイントがSocket.ioイベントをブロードキャストしていなかった → 他のユーザーの画面から消えない
3. `window.confirm()`がPlaywrightのモックを通らなかった

**解決策**：
```typescript
// client.ts
const response = await fetch(url, { method: 'DELETE', ... });
if (response.status === 204) return undefined as T;  // JSONを読まない
return response.json();
```

**教訓**：`catch(() => {})` でエラーを握りつぶすのは最悪のデバッグ阻害要因。

---

## 落とし穴 #4: Nginxのoverflow + createPortalの組み合わせ

**状況**：チャンネル一覧の「…」メニューがサイドバーの下端で切れて表示されない。

**原因**：サイドバーに`overflow-y-auto`が設定されていると、その子要素の`absolute`配置は親の`overflow`でクリッピングされる（CSSの仕様）。

**解決策**：`createPortal(document.body)` で DOM ツリーのルートに描画し、`getBoundingClientRect()`で座標を取得して`fixed`で配置する。

```typescript
// PortalMenu コンポーネント
const PortalMenu = ({ triggerRef, children }) => {
  const rect = triggerRef.current.getBoundingClientRect();
  return createPortal(
    <div style={{ position: 'fixed', top: rect.bottom, left: rect.left }}>
      {children}
    </div>,
    document.body  // DOMのルートに描画
  );
};
```

---

## 落とし穴 #5: DmRoomのワークスペーススコープ漏れ

**状況**：チームAでDMを作成すると、チームBにも同じDMが表示された。

**原因**：`DmRoom`モデルに`workspaceId`が存在せず、DM がユーザー間のグローバルな部屋として設計されていた。

**解決策**：`DmRoom`に`workspaceId`カラムを追加し、全レイヤー（controller → service → repository）に`workspaceId`フィルタを伝播させた。

**教訓**：「このデータはどのスコープで独立するか」を設計の最初から考える。

---

## 落とし穴 #6: IAMポリシーのStatement分割

**状況**：GitHub ActionsからSSM SendCommandを実行すると`AccessDeniedException`が発生した。

**原因**：SSMドキュメントARNとEC2インスタンスARNを同じStatementにまとめ、`ssm:resourceTag/`条件を付与していた。この条件はEC2インスタンスARNにのみ適用できるが、ドキュメントARNに対して評価されると常に拒否になる。

**解決策**：Statementを3つに分割。

```hcl
statement {
  sid = "SSMSendCommandDocument"
  actions = ["ssm:SendCommand"]
  resources = ["arn:aws:ssm:*:*:document/AWS-RunShellScript"]
  # 条件なし
}

statement {
  sid = "SSMSendCommandInstance"
  actions = ["ssm:SendCommand"]
  resources = ["arn:aws:ec2:${var.region}:${data.aws_caller_identity.current.account_id}:instance/${aws_instance.app.id}"]
  # タグ条件あり
}
```

---

## 落とし穴 #7: sleep による CI の競合状態

**状況**：`sleep 10` でサーバー起動を待っていたが、CI環境では起動時間が不定のためテストが不安定だった。

**解決策**：`wait-on`を使ってHTTPポーリングで待機する。

```yaml
# NG
- run: npm start &
- run: sleep 10
- run: npm test

# OK
- run: npm start &
- run: npx wait-on http://localhost:4000/health --timeout 60000
- run: npm test
```

---

# 10. 問題集

自分で考えてみましょう！わからなからa devlog.md と各章を参照してください。

---

## 基礎問題

### Q1. 三層構造について
NestJSのController・Service・Repositoryはそれぞれ何の責務を持っていますか？なぜこの3つに分けるのですか？

<details>
<summary>ヒント</summary>
「変更の影響範囲を小さくする」「テストを書きやすくする」という観点から考えてみてください。
</details>

---

### Q2. JWTについて
JWTを使った認証の流れを、「ログイン時」と「APIリクエスト時」に分けて説明してください。JWTのペイロードは「秘密情報」を含めていいですか？理由も答えてください。

---

### Q3. N+1問題について
チャンネル一覧を取得する際にN+1問題が発生するのはどんな状況ですか？Prismaを使ってどう解決しましたか？

---

### Q4. カーソルベースページネーションについて
「ページ番号方式」と「カーソルベース方式」を比較し、チャットアプリにカーソルベースが適している理由を説明してください。

---

## 応用問題

### Q5. IDOR脆弱性について
以下のコードの問題点を指摘し、修正案を書いてください：

```typescript
// ChannelsController
@Delete(':channelId')
@UseGuards(JwtAuthGuard, WorkspaceMemberGuard)
async deleteChannel(
  @Param('workspaceId') wsId: string,
  @Param('channelId') channelId: string,
  @Request() req,
) {
  const isOwner = await this.workspacesRepo.isOwner(req.user.userId, wsId);
  if (!isOwner) throw new ForbiddenException();
  
  return this.channelsService.deleteChannel(channelId);  // ← ここに問題あり
}
```

<details>
<summary>ヒント</summary>
①channelService.deleteChannel(channelId) はchannelIdが本当にwsIdのWSに属するか確認しているか？
② isOwner に渡している wsId は URL パラメータだが、攻撃者が操作できる値ではないか？
</details>

---

### Q6. Zustandとクロージャについて
以下のuseEffectはなぜ問題になりますか？どう修正すればよいですか？

```typescript
const messages = useMessageStore(state => state.messages);

useEffect(() => {
  socket.on('thread:reply', (reply) => {
    const parentMsg = messages.find(m => m.id === reply.parentId);
    if (parentMsg) {
      // 返信数を更新する処理
    }
  });
  
  return () => socket.off('thread:reply');
}, [socket]); // messagesを意図的に依存配列から外した
```

<details>
<summary>ヒント</summary>
socketイベントのコールバック内の `messages` は、useEffectが最初に実行された時点のスナップショットです。その後messagesが更新されても、コールバック内からは古い値しか見えません（クロージャの問題）。Zustandの `getState()` を使ってみてください。
</details>

---

### Q7. Socket.ioのルーム設計について
RaiseChatでは「通知」を `user:{userId}` ルームで配信しています。なぜ `workspace:{workspaceId}` ルームや `channel:{channelId}` ルームを使わないのですか？

---

### Q8. トランザクションについて
ワークスペース作成時に `prisma.$transaction` を使っています。トランザクションを使わない場合、どのような問題が起きる可能性がありますか？

---

### Q9. Sentryについて
RaiseChatではどのエラーをSentryに送り、どのエラーは送らないようにしていますか？その理由は？

---

## 設計問題

### Q10. 技術選定の説明
採用担当者に「なぜNestJSを使ったのですか？Expressではダメだったのですか？」と聞かれました。どう答えますか？

---

### Q11. DBの設計判断
「スレッドはなぜ別の`threads`テーブルを作らず、`messages`テーブルの自己参照で管理したのですか？」と聞かれました。どう答えますか？また、この設計のデメリット（トレードオフ）も答えてください。

---

### Q12. インフラの判断
「Vercel + RenderではなくAWS + Terraformを選んだ理由は何ですか？費用がかかるのになぜですか？」と聞かれました。どう答えますか？

---

## チャレンジ問題

### Q13. 改善提案
現在のRaiseChatに以下を追加するとしたら、どこを変更しますか？設計の方針を考えてみてください：

**「メッセージの既読管理」機能**（各チャンネルで「未読のメッセージは何件か」を正確に管理する）

ヒント：
- どのテーブルを追加/変更する必要があるか？
- いつ「既読」にするか？（チャンネルを開いた時？スクロールした時？）
- N+1問題が発生しそうな箇所はどこか？

---

### Q14. セキュリティレビュー
現在のJWT実装（アクセストークンのみ、有効期限7日）のセキュリティ上の問題点を説明し、本番グレードの改善案を提案してください。

ヒント：
- トークンが漏洩した場合どうなるか？
- リフレッシュトークンとは何か？
- Redisをどう使うか？

---

### Q15. アーキテクチャ拡張
現在のRaiseChatは1台のEC2で動いています。ユーザーが1000倍に増えた場合、何が問題になりますか？どう対処しますか？

ヒント：
- Socket.ioのルームはどこで管理されているか？
- EC2を複数台にしたら何が起きるか？
- Redis Adapterとは何か？

---

---

# 11. 問題集の模範解答

> 学習の本質は「自分の言葉で答えを作ること」です。まずは解答を見ずに自分で答えてから、ここで答え合わせをしてください。
> これらは「唯一の正解」ではなく、面接で説明する際の「型」として参考にしてください。

---

## 基礎問題の解答

### A1. 三層構造について

**各層の責務**

- **Controller**：HTTPの入口/出口の窓口。URLの受付（`@Get`/`@Post`）・入力バリデーション（DTO）を行い、Serviceを呼んで結果をレスポンスとして返す。HTTPを知っている唯一の層。
- **Service**：ビジネスロジック（アプリ独自のルール・判断）を担当。権限判定・IDORチェック・トランザクション制御など。DBの詳細もHTTPの詳細も知らない。
- **Repository**：DBへの読み書きを担当（ORM=Prismaを使う）。Serviceからデータの保存先を隠蔽する。

**なぜ3つに分けるか**

1. **変更の影響範囲を小さくする**：DBを変えてもRepositoryだけ修正すればよい。Serviceは無傷。
2. **テストを書きやすい**：各層を独立してテストできる。Serviceは Repositoryをモックして単体テストできる。
3. **責務が明確でコードが読みやすい**：チームでの分業・後からの保守がしやすい。

**深掘り対策**：「ServiceがPrismaを直接呼べばよくない？」と聞かれたら→「ServiceがDBの実装に依存してしまう。分けることで①DB差し替えが楽②Repositoryをモックしてテストできる③同じDB操作を複数Serviceで再利用できる」

---

### A2. JWTについて

**ログイン時**：ユーザーがID/パスワードを送信 → サーバーがbcryptでパスワードを検証 → 正しければJWT（アクセストークン）を発行して返す → クライアントがlocalStorageに保存。

**APIリクエスト時**：保存したトークンを `Authorization: Bearer <token>` ヘッダーで送信 → サーバーがJwtAuthGuardで署名を検証 → 有効ならリクエストを処理。JWTはステートレスなので、サーバーはセッションを保持せず毎回トークンで本人確認する。

**秘密情報を含めていいか → ❌ 含めてはいけない**

JWTのペイロードはハッシュ化・暗号化されておらず、**Base64エンコードされているだけで誰でもデコードできる**。署名は「改ざん検知」はできるが「中身を隠す」ことはできない。そのため `userId` など読まれても問題ない情報のみ入れる。

> ⚠️ よくある誤解：「JWTはbcryptでハッシュ化されているから秘密情報を入れてもいい」は**間違い**。bcryptはパスワードをDBに保存する時のハッシュ化であり、JWTとは無関係。

---

### A3. N+1問題について

**どんな状況で起きるか**：チャンネル一覧と一緒に「各チャンネルのメンバー数」を表示しようとした時。チャンネルを10件取得した後（1クエリ）、各チャンネルのメンバー数を1件ずつ取得すると（10クエリ）、合計11クエリ＝N+1になる。「一覧（1回）＋各要素の関連データ（N回）」という構造で発生する。

**Prismaでの解決**：`findMany` の `select` に `_count` を使い、メンバー数の集計を同じクエリに含めた。Prismaがこれを裏でJOIN/集計クエリに変換するため、1クエリで取得できN+1を解消した。

```typescript
prisma.channel.findMany({
  select: { id: true, name: true, _count: { select: { members: true } } }
})
```

**深掘り対策**：メッセージ一覧でも同じ問題が起きた（devlog #24）。投稿者・添付・リアクションを1件ずつ取るとN+1になるため、`MESSAGE_SELECT` 共通定数で関連テーブルをまとめて取得した。ただしリアクション集計は `groupBy` だとN+1になるので、全リアクションを1クエリで取得しJSのMapで集計した（常にJOINが最適とは限らない）。

---

### A4. カーソルベースページネーションについて

**ページ番号方式（オフセット方式）**：N〜M件目をOFFSETで指定して取得。ブログ・ECサイト向き。ページ番号を振れるのが強み。弱みは①OFFSETが大きいと前のデータを数えるため重い②リアルタイムでデータが増えると境界がズレる。

**カーソルベース方式**：「基準（カーソル＝最後に見たメッセージのID）」を起点にN件取得する。無限スクロール向き。

**チャットに適している最大の理由**：チャットは常に新着メッセージが追加される。ページ番号方式だと、過去を遡る最中に新着が来るとページの境界がズレて**重複表示や見逃しが発生する**。カーソルベースは「特定のIDより前」という絶対的な基準で取得するため、新着が増えてもズレない。加えてOFFSETを使わないので大量データでも高速。

> ポイントは「速いから」だけでなく「**リアルタイムで新着が増えてもズレないから**」が核心。

---

## 応用問題の解答

### A5. IDOR脆弱性について

**問題点（2つ）**

1. **親子関係を検証していない**：`deleteChannel(channelId)` が `channelId` だけで削除しており、そのチャンネルが本当に `wsId` に属するか確認していない。攻撃者が自分のWSのオーナーであれば、別WSのchannelIdを指定して他人のチャンネルを削除できる。
2. **権限チェックにURLパラメータを使っている**：`isOwner(userId, wsId)` の `wsId` はURL由来。攻撃者が自分がオーナーのWSのIDを書けば `isOwner` が必ず `true` になる。

**修正案**：channelIdからDBを辿って本当のworkspaceIdを取得し、それで検証する。

```typescript
// ChannelsService
async deleteChannel(channelId: string, wsId: string, userId: string) {
  const channel = await this.channelsRepo.findById(channelId);
  if (!channel) throw new NotFoundException();
  // ① 親子関係を検証（DB由来のworkspaceIdとURLのwsIdを比較）
  if (channel.workspaceId !== wsId) throw new NotFoundException(); // 404
  // ② 権限チェックはDB由来のworkspaceIdを使う
  const isOwner = await this.workspacesRepo.isOwner(userId, channel.workspaceId);
  if (!isOwner) throw new ForbiddenException();
  return this.channelsRepo.delete(channelId);
}
```

**ポイント**：①403ではなく**404を返す**（存在自体を隠すため）②権限チェックはURL由来でなく**DBから辿った本物の親ID**を使う③検証はServiceに置く（HTTP以外の経路でも再利用できる）。

---

### A6. Zustandとクロージャについて

**なぜ問題か**：`socket.on` のコールバックは、useEffectが最初に実行された時点の `messages`（空配列）を**クロージャで閉じ込めて覚える**。依存配列が `[socket]` でmessagesが入っていないため、messagesが更新されてもuseEffectは再実行されず、コールバックは古い `[]` を見続ける。結果、`messages.find(...)` が常に失敗し、返信数が更新されない。

**なぜ依存配列から外したのか**：messagesを依存配列に入れると、messagesが変わるたびにuseEffectが再実行され `socket.on` が二重登録されてしまう。それを避けて外したが、今度はクロージャ問題が発生するというジレンマ。

**修正案**：コールバック内で `getState()` を使い、その瞬間の最新値を取りに行く。

```typescript
useEffect(() => {
  socket.on('thread:reply', (reply) => {
    const { messages } = useMessageStore.getState(); // 常に最新
    const parentMsg = messages.find(m => m.id === reply.parentId);
    if (parentMsg) { /* 返信数を更新 */ }
  });
  return () => socket.off('thread:reply');
}, [socket]); // 依存配列は [socket] のままでよい
```

**覚え方**：`socket.on`/`setTimeout` の中でstateを使うときはクロージャ問題を疑い、`getState()` で最新を取りに行く。

---

### A7. Socket.ioのルーム設計について

**ルームは「誰に届けたいか（配信範囲）」で選ぶ。**

- `workspace:{workspaceId}` → ワークスペース全員に届く
- `channel:{channelId}` → チャンネルメンバー全員に届く
- `user:{userId}` → そのユーザー1人だけに届く

通知は「受信者本人1人」だけに届けるべきもの。`workspace` や `channel` ルームを使うと、本人宛ての通知が無関係な人にも漏れてしまう。`user:{userId}` なら本人だけに正確に届けられる。

**さらに**：同じユーザーが複数デバイス・複数タブでログインしていても、すべて同じ `user:{userId}` ルームに参加させておけば、全デバイスに同時に通知できる（マルチデバイス対応）。

---

### A8. トランザクションについて

ワークスペース作成は内部で2つのDB操作を行う：①workspacesテーブルにWS作成②channelsテーブルに#generalを自動作成。

トランザクションを使わないと、①が成功した後に②が失敗した場合、「**ワークスペースは存在するが#generalチャンネルがない**」という中途半端なデータ（データ不整合）が残る。ユーザーがそのWSを開いてもチャンネルがなく、アプリが正しく動作しない。

`$transaction` で2つの操作を包むと、「**全部成功するか、全部失敗するか**」（原子性＝Atomicity）が保証される。②が失敗すれば①も自動でロールバックされ、中途半端なデータは残らない。

> ⚠️ 「DBが壊れて動かない」のではなく「**中途半端なデータが残る**」のが正確な問題。DB自体は正常に動き続ける。

---

### A9. Sentryについて

**送らないエラー**：4xx系（クライアントのミス・ユーザー原因）、既知のPrismaエラー（P2002＝重複、P2025＝レコード未存在）。

**送るエラー**：500系・上記以外の予期しないエラー（DB接続断、null参照のバグなど）。

**理由**：すべてのエラーを送ると膨大になりノイズになる。4xxやP2002などは「想定済み」のエラーで、バリデーションやAllExceptionsFilterで適切に処理済み（直す必要がない）。Sentryの目的は「開発者が気づいて直すべきエラーに気づくこと」なので、想定外のエラーだけに絞ることで、本当に対応すべきエラーに集中できる。

振り分けは `AllExceptionsFilter` の中で行い、予期しないエラーのみ `captureException` でSentryに送り、`Logger.error` でログにも記録する。

---

## 設計問題の解答

### A10. 技術選定の説明（NestJS vs Express）

チーム開発を想定し、誰が見ても分かりやすいコードにすることを重視したため。

**Expressの弱点**：自由度が高い反面、設計のルールがフレームワークから強制されないため、開発者ごとに書き方がバラつきやすい。チームだと混乱が起きる。

**NestJSの強み**：Controller・Service・Repositoryの三層構造が強制されるため、誰が書いても同じ構造になり、分業や保守がしやすい。具体的には `@UseGuards` でGuardを重ねるだけで認証・認可を宣言的に書け、DIによりテスト時にRepositoryをモックしやすい。Socket.ioも公式サポートでチャットアプリに適していた。

学習コストは高いが、現場レベルの設計を自分で実装して学びたかったため、あえてNestJSを選んだ。

---

### A11. DBの設計判断（スレッドの自己参照）

スレッドの返信も本質的にはメッセージの一種なので、別テーブルを作らず `messages` テーブルの `thread_id` による自己参照で管理した（親：`thread_id = null`、返信：`thread_id = 親のid`）。テーブルが増えず構造がシンプルになる。

**デメリット（トレードオフ）**：将来スレッドに固有の機能（スレッド単位の既読管理・通知設定など）を追加したくなった時に実装が複雑になる。`threads` テーブルがあればそのテーブルに情報をぶら下げられるが、自己参照だと「スレッドというまとまり」を表す独立した場所がない。

**それでも選んだ理由**：今回はポートフォリオのスコープとして、そうしたスレッド固有の機能は不要と判断したため。Slackも近いシンプルな構造を採用している。

---

### A12. インフラの判断（AWS+Terraform vs Vercel+Render）

IaC（Infrastructure as Code）の考えに則り、インフラをコードで管理したかったのが主な理由。

Vercel+Renderは無料枠があり費用は抑えられるが、マネージドPaaSのためTerraformでコード管理できるリソースが限られる。AWSならVPC・EC2・RDS・IAMなどをTerraformで一元管理でき、**同じインフラ環境を何度でも再現できる**。

**技術的な必然性**：RaiseChatはSocket.ioでリアルタイム通信を行うため、常時接続を保てるEC2+ALB構成が必要。Vercelのサーバーレスではwebsocketの常時接続が難しい。

費用はかかるが、学習目的かつ現場を想定し、「インフラをコードで管理し再現できる」状態まで作り込む価値が費用を上回ると判断した。

---

## チャレンジ問題の解答

### A13. 既読管理機能の設計

**テーブル**：`channel_read_status`（`userId`, `channelId`, `lastReadMessageId`）を新設する。「各ユーザーが各チャンネルをどこまで読んだか」を1行で持つ。

> ⚠️ messagesテーブルに既読/未読を持たせるのはNG。既読状態は「人によって違う」（田中は既読、鈴木は未読）ため、1メッセージ＝1行では表現できない。reactionsやchannel_membersと同じ「ユーザー×対象」の中間テーブルパターンが必要。チャットは上から順に読むので「1件ずつの既読」より「どこまで読んだか」の線引きで十分。

**既読タイミング**：ChannelPageのマウント時に `lastReadMessageId` を最新メッセージのIDに更新する。これにより通知経由でもサイドバーから直接クリックでも既読になる（devlog #87で実際に踏んだ課題）。

**未読件数**：`lastReadMessageId` より後のメッセージ件数 ＝ 未読件数。

**N+1対策**：サイドバーで全チャンネルの未読件数を表示する時にN+1の危険（チャンネル一覧＋各チャンネルの未読件数）。`GROUP BY` で1クエリ集計するか、`unreadCount` をキャッシュして新着時に増分・既読時にリセットする。

---

### A14. JWT本番グレード改善

**現状の問題**：アクセストークンのみ・有効期限7日のため、トークンが漏洩すると7日間悪用され続ける。

**改善案（2種トークン）**：アクセストークン（15分）とリフレッシュトークン（30日）を組み合わせる。アクセストークンを短くすることで漏洩時の被害を最小化し、期限切れ時はリフレッシュトークンで自動再取得することで利便性も保つ。

**Redisの役割**：JWTはステートレスなため、ログアウトしてもトークンを無効化できない。そこでRedisを使い、ログアウト時にトークンをブラックリストに登録する。Redisはメモリ上の高速なデータ保管庫なので、毎リクエストでブラックリストを確認してもレイテンシがほぼ増えない。さらにTTL（有効期限）で期限切れトークンを自動削除でき、メモリも膨らまない。リフレッシュトークンのローテーション（使うたびに新しいものに入れ替え）にも使える。

> Redisはトークン生成ライブラリではなく、**メモリ上の高速なDB**。PostgreSQLと並ぶ存在で、Service→Repository経由でアクセスする（三層構造はそのまま）。

---

### A15. スケールアウト（ユーザー1000倍）

**問題1：負荷** — 1台のEC2では処理しきれない。対策はサーバーの台数を増やす**スケールアウト（水平スケール）**で、ALBが各EC2にリクエストを振り分ける。

**問題2：Socket.ioのルームがEC2ごとにバラバラ** — Socket.ioのルーム情報は各EC2の**メモリ上**にある。複数台にすると、田中がEC2-Aに、佐藤がEC2-Bに接続している場合、同じチャンネルにいてもEC2-Aからのメッセージが佐藤に届かない（各EC2は自分のメモリのルームしか知らない）。

**対策：Redis Adapter** — 全EC2をRedis経由で接続し、メッセージをRedisのPub/Subで全EC2に共有する。これによりどのEC2に繋がっていても同じチャンネルの全員にメッセージが届く。

> **ALBとRedis Adapterの違い**：ALBは「入口でリクエストを各EC2に振り分ける（交通整理）」、Redis Adapterは「EC2同士を繋いでメッセージを共有する（連絡係）」。役割が全く違う。

**その他**：DB負荷にはリードレプリカ（読み取り専用の複製）、トークン確認にはRedis、同じユーザーを同じEC2に繋ぐスティッキーセッションなどを組み合わせる。

> 補足：サーバーレス（Vercel等）ではWebSocketの常時接続が維持できないため、Socket.ioもRedis Adapterも成立しない。リアルタイムをやるならPusher・Ablyなど外部サービスに委託する。RaiseChatがEC2を選んだ理由（A12）がここに繋がる。

---

## 解答を見た後の学び方

模範解答を読んだら、もう一度「自分の言葉」で答え直してみてください。

採用面接では「正解を暗記しているか」ではなく、「自分が作ったものを自分の言葉で説明できるか」が見られます。特に設計問題（A10〜A12）は、**①結論→②選ばなかった方の良さも認める→③選んだ方の強みを対比→④トレードオフを正直に→⑤それでも選んだ理由**という型で語れると、説得力が増します。

---

## まとめ：このプロジェクトで学んだこと

```
フロントエンド：
  ✅ Next.js App Router でのページ構成
  ✅ Zustand による状態管理（getState()パターン含む）
  ✅ Socket.io-client でのリアルタイム受信
  ✅ react-hook-form + zod でのフォームバリデーション
  ✅ createPortal を使ったUI（overflow制約の回避）

バックエンド：
  ✅ NestJS の三層構造（Controller/Service/Repository）
  ✅ JWT + bcrypt による認証
  ✅ Guard による多層認可
  ✅ Prisma の $transaction・N+1対策・カーソルページネーション
  ✅ Socket.io Gateway でのリアルタイム通信
  ✅ ソフトデリート設計
  ✅ マジックバイト検証

セキュリティ：
  ✅ IDOR脆弱性の理解と2層防御
  ✅ URLパラメータを権限チェックに使ってはいけない原則
  ✅ ユーザー列挙攻撃への対策
  ✅ ファイルアップロードの多層セキュリティ

インフラ：
  ✅ Docker マルチステージビルド
  ✅ Terraform による IaC
  ✅ GitHub Actions OIDC認証
  ✅ SSM Session Manager
  ✅ Nginx リバースプロキシ

テスト：
  ✅ テストピラミッドの概念
  ✅ 実DBを使った結合テストの必要性
  ✅ Playwright での2ブラウザコンテキストE2E
  ✅ k6 によるパフォーマンステスト
  ✅ PR時・nightly でのテスト分離戦略
```

このプロジェクトを通じて、フロントエンドからインフラまでの「フルスタック」を自分の手で実装し、運用まで持っていくことができました。技術選定の理由・トレードオフ・失敗から学んだ教訓、すべてを自分の言葉で語れることが、本当の意味での「理解」です。

---

*この教科書は RaiseChat の devlog.md・architecture.md を基に作成しました。*
*詳細な実装の判断理由は [docs/devlog.md](./devlog.md) を参照してください。*
