# 第1章: shadcn/ui の技術的原理と思想

## 📖 はじめに

shadcn/uiは、従来のコンポーネントライブラリとは一線を画す、革新的なアプローチを採用しています。このチャプターでは、その技術的原理と設計思想を深く理解していきます。

## 🎯 shadcn/ui とは何か

### 従来のライブラリとの違い

shadcn/uiは**コンポーネントライブラリではありません**。これが最も重要な理解のポイントです。

**従来のアプローチ（Material-UI、Ant Design など）:**
```bash
npm install @mui/material
```
```jsx
import { Button } from '@mui/material'

function App() {
  return <Button>Click me</Button>
}
```

**shadcn/uiのアプローチ:**
```bash
npx shadcn-ui@latest add button
```
```jsx
import { Button } from '@/components/ui/button'

function App() {
  return <Button>Click me</Button>
}
```

一見似ていますが、決定的な違いがあります：

| 特徴 | 従来のライブラリ | shadcn/ui |
|------|------------------|-----------|
| 配布方法 | npm パッケージ | CLIでコードをコピー |
| 所有権 | node_modules に存在 | あなたのプロジェクト内 |
| カスタマイズ性 | propsやテーマ設定 | コード自体を編集可能 |
| 依存関係 | パッケージに依存 | 自分のコードとして管理 |
| バージョン管理 | パッケージのバージョン | Git で管理 |

## 🏗️ 設計思想

### 1. "Copy & Paste" の哲学

shadcn/uiの核心的な思想は **「コンポーネントはあなたのものであるべき」** です。

#### なぜこのアプローチなのか？

**問題点の認識:**
- 既存のライブラリは抽象化しすぎて、カスタマイズが困難
- スタイルの上書きでハックが必要になる
- アップデートで予期せぬ変更が発生
- 使わない機能も含めてバンドルサイズが大きくなる

**shadcn/uiの解決策:**
```
コンポーネントをあなたのプロジェクトにコピー
↓
完全な制御権を獲得
↓
必要に応じて自由に変更
```

### 2. 構成可能性（Composability）

shadcn/uiは**Radix UI**を基盤としています。これにより、以下が実現されます：

```jsx
// Radix UIの構成可能なAPI
<Dialog>
  <DialogTrigger>Open</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>タイトル</DialogTitle>
      <DialogDescription>説明文</DialogDescription>
    </DialogHeader>
    <DialogFooter>
      <Button>閉じる</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

**構成可能性の利点:**
- 必要な部分だけを使える
- コンポーネントの構造が明確
- 柔軟なカスタマイズが可能
- アクセシビリティが組み込み済み

### 3. ユーティリティファースト（Tailwind CSS）

shadcn/uiは**Tailwind CSS**を採用しています。

**従来のCSS-in-JSアプローチ:**
```jsx
const StyledButton = styled.button`
  background-color: ${props => props.primary ? 'blue' : 'gray'};
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;

  &:hover {
    background-color: ${props => props.primary ? 'darkblue' : 'darkgray'};
  }
`
```

**Tailwindアプローチ:**
```jsx
<button className="bg-blue-500 hover:bg-blue-700 px-4 py-2 rounded-md">
  Click me
</button>
```

**なぜTailwindなのか？**
- ✅ ユーティリティクラスによる高速な開発
- ✅ 一貫性のあるデザインシステム
- ✅ ツリーシェイキングによる最適化
- ✅ カスタマイズの容易さ

## 🔧 技術スタック

shadcn/uiは以下の技術の上に構築されています：

### 1. Radix UI（Primitive）

**役割:** アクセシブルで堅牢なコンポーネントの基盤

```jsx
// Radix UIが提供するプリミティブ
import * as Dialog from '@radix-ui/react-dialog'
import * as DropdownMenu from '@radix-ui/react-dropdown-menu'
import * as Tooltip from '@radix-ui/react-tooltip'
```

**Radix UIの特徴:**
- **アクセシビリティ:** ARIA標準に完全準拠
- **無スタイル:** スタイリングの自由度が高い
- **キーボードナビゲーション:** フルサポート
- **フォーカス管理:** 自動的に適切に処理

**具体例:**
```jsx
// Radix UIのフォーカストラップの例
<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay />
    <Dialog.Content>
      {/* フォーカスは自動的にここに移動 */}
      <Dialog.Title>タイトル</Dialog.Title>
      <Dialog.Description>内容</Dialog.Description>
      <Dialog.Close>閉じる</Dialog.Close>
      {/* Escキーやオーバーレイクリックで閉じる動作も自動 */}
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

### 2. Tailwind CSS（スタイリング）

**役割:** ユーティリティファーストのスタイリング

**設計システムの例:**
```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        // ... more colors
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
    },
  },
}
```

**CSS変数との組み合わせ:**
```css
/* globals.css */
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  --primary: 210 40% 98%;
  --primary-foreground: 222.2 47.4% 11.2%;
}
```

### 3. class-variance-authority (CVA)

**役割:** 型安全なバリアント管理

```tsx
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva(
  // ベースクラス
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none ring-offset-background",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "underline-offset-4 hover:underline text-primary",
      },
      size: {
        default: "h-10 py-2 px-4",
        sm: "h-9 px-3 rounded-md",
        lg: "h-11 px-8 rounded-md",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

// 使用例
<Button variant="destructive" size="lg">
  削除
</Button>
```

**CVAの利点:**
- 型安全なバリアント
- デフォルト値の設定
- 組み合わせ可能なバリアント
- IntelliSenseのサポート

### 4. clsx / tailwind-merge

**役割:** クラス名の結合と重複解決

```tsx
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// 使用例
cn(
  "px-4 py-2",           // ベースクラス
  "bg-blue-500",         // 条件付きクラス
  isActive && "bg-red-500", // bg-red-500が優先される
  className              // 外部から渡されたクラス
)
```

**なぜこれが必要か？**
```tsx
// 問題: 両方のクラスが適用されてしまう
<div className="bg-blue-500 bg-red-500"> {/* どちらが優先？ */}

// 解決: tailwind-mergeが適切に処理
cn("bg-blue-500", "bg-red-500") // => "bg-red-500"
```

## 🎨 デザインシステムの構築

### カラーシステム

shadcn/uiは**HSL色空間**を使用します。

**なぜHSLなのか？**
```css
/* RGB: 色の調整が直感的ではない */
--primary: rgb(59, 130, 246);

/* HSL: 色相、彩度、明度を独立して調整可能 */
--primary: hsl(221, 91%, 60%);

/* ダークモードでの調整が簡単 */
--primary: hsl(221, 91%, 60%); /* ライトモード */
--primary: hsl(221, 91%, 40%); /* ダークモード: 明度だけ変更 */
```

**セマンティックカラー:**
```css
:root {
  /* 背景と前景 */
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;

  /* UI要素 */
  --card: 0 0% 100%;
  --card-foreground: 222.2 84% 4.9%;

  /* アクション */
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;

  /* 状態 */
  --destructive: 0 84.2% 60.2%;
  --destructive-foreground: 210 40% 98%;
}
```

### スペーシングとサイジング

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
      },
    },
  },
}
```

### タイポグラフィ

```tsx
// typography.tsx
const typographyVariants = cva("", {
  variants: {
    variant: {
      h1: "scroll-m-20 text-4xl font-extrabold tracking-tight lg:text-5xl",
      h2: "scroll-m-20 border-b pb-2 text-3xl font-semibold tracking-tight first:mt-0",
      h3: "scroll-m-20 text-2xl font-semibold tracking-tight",
      p: "leading-7 [&:not(:first-child)]:mt-6",
      lead: "text-xl text-muted-foreground",
      large: "text-lg font-semibold",
      small: "text-sm font-medium leading-none",
      muted: "text-sm text-muted-foreground",
    },
  },
})
```

## 🧩 コンポーネントの構造

### 典型的なshadcn/uiコンポーネントの構造

```tsx
// components/ui/button.tsx
import * as React from "react"
import { Slot } from "@radix-ui/react-slot"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

// 1. バリアントの定義
const buttonVariants = cva(
  // ベーススタイル
  "inline-flex items-center justify-center rounded-md text-sm font-medium",
  {
    // バリアント
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground",
        outline: "border border-input hover:bg-accent",
        ghost: "hover:bg-accent hover:text-accent-foreground",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

// 2. 型定義
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
}

// 3. コンポーネント実装
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

### コンポーネント設計のパターン

**1. Compound Components（複合コンポーネント）**

```tsx
// Card コンポーネントの例
<Card>
  <CardHeader>
    <CardTitle>タイトル</CardTitle>
    <CardDescription>説明</CardDescription>
  </CardHeader>
  <CardContent>
    メインコンテンツ
  </CardContent>
  <CardFooter>
    フッター
  </CardFooter>
</Card>
```

**実装:**
```tsx
const Card = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div
      ref={ref}
      className={cn("rounded-lg border bg-card text-card-foreground shadow-sm", className)}
      {...props}
    />
  )
)

const CardHeader = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div
      ref={ref}
      className={cn("flex flex-col space-y-1.5 p-6", className)}
      {...props}
    />
  )
)

// ... CardTitle, CardDescription, CardContent, CardFooter も同様
```

**2. Polymorphic Components（ポリモーフィックコンポーネント）**

```tsx
// asChild プロップで要素を変更可能
<Button asChild>
  <a href="/about">リンクとしてのボタン</a>
</Button>

// 実装は Radix UI の Slot を使用
const Comp = asChild ? Slot : "button"
```

## 🔍 アクセシビリティ

shadcn/uiは、Radix UIのおかげでアクセシビリティが組み込まれています。

### ARIA属性の自動管理

```tsx
// DialogコンポーネントのARIA属性
<Dialog.Root>
  <Dialog.Trigger aria-haspopup="dialog">Open</Dialog.Trigger>
  <Dialog.Content
    role="dialog"
    aria-labelledby="dialog-title"
    aria-describedby="dialog-description"
  >
    <Dialog.Title id="dialog-title">タイトル</Dialog.Title>
    <Dialog.Description id="dialog-description">説明</Dialog.Description>
  </Dialog.Content>
</Dialog.Root>
```

### キーボードナビゲーション

- **Tab**: フォーカス移動
- **Enter/Space**: アクション実行
- **Escape**: ダイアログやメニューを閉じる
- **Arrow keys**: リスト内の移動

### スクリーンリーダーサポート

すべてのコンポーネントはスクリーンリーダーで適切に読み上げられます。

## 📦 依存関係の管理

### peer dependencies

```json
{
  "peerDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
```

### 最小限の依存

各コンポーネントは必要な依存関係のみをインストール：

```bash
# Buttonコンポーネントの場合
npx shadcn-ui@latest add button

# 自動的にインストールされる:
# - @radix-ui/react-slot
# - class-variance-authority
# - clsx
# - tailwind-merge
```

## 🎓 まとめ

shadcn/uiの技術的原理：

1. **所有権の重視**: コンポーネントはあなたのプロジェクトに存在
2. **構成可能性**: Radix UIによる柔軟な構造
3. **ユーティリティファースト**: Tailwind CSSによる効率的なスタイリング
4. **型安全性**: TypeScriptとCVAによる堅牢な開発
5. **アクセシビリティ**: 標準準拠の実装
6. **最小限の依存**: 必要なものだけをインストール

次のチャプターでは、これらの原理を活かした実際のコンポーネント開発について学びます。

---

**次へ:** [第2章: コンポーネント開発の基礎](./02-component-development.md)
