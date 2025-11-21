# 第4章: プロジェクトセットアップ詳細

## 📖 はじめに

このチャプターでは、shadcn/uiを使ったプロジェクトのセットアップについて、より詳細に学びます。各フレームワークでの設定方法、設定ファイルの詳細、ベストプラクティスを解説します。

## 🎯 フレームワーク別セットアップ

### Next.js (App Router)

**推奨構成**

```bash
# プロジェクト作成
npx create-next-app@latest my-app --typescript --tailwind --app

# shadcn/ui初期化
npx shadcn-ui@latest init
```

**ディレクトリ構造:**
```
my-app/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # ルートレイアウト
│   │   ├── page.tsx            # ホームページ
│   │   └── globals.css         # グローバルスタイル
│   ├── components/
│   │   ├── ui/                 # shadcn/uiコンポーネント
│   │   └── [feature]/          # 機能別コンポーネント
│   ├── lib/
│   │   └── utils.ts            # ユーティリティ関数
│   └── types/                  # 型定義
├── public/                     # 静的ファイル
├── components.json             # shadcn/ui設定
├── tailwind.config.ts          # Tailwind設定
├── tsconfig.json              # TypeScript設定
└── package.json
```

**layout.tsx の設定:**
```tsx
// src/app/layout.tsx
import type { Metadata } from "next"
import { Inter } from "next/font/google"
import "./globals.css"

const inter = Inter({ subsets: ["latin"] })

export const metadata: Metadata = {
  title: "My App",
  description: "Built with shadcn/ui",
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="ja" suppressHydrationWarning>
      <body className={inter.className}>{children}</body>
    </html>
  )
}
```

### Next.js (Pages Router)

```bash
# プロジェクト作成
npx create-next-app@latest my-app --typescript --tailwind

# App Routerを使わない選択をする
✔ Would you like to use App Router? No

# shadcn/ui初期化
npx shadcn-ui@latest init
```

**ディレクトリ構造:**
```
my-app/
├── src/
│   ├── pages/
│   │   ├── _app.tsx            # アプリケーションルート
│   │   ├── _document.tsx       # HTMLドキュメント
│   │   └── index.tsx           # ホームページ
│   ├── components/
│   │   └── ui/                 # shadcn/uiコンポーネント
│   ├── lib/
│   └── styles/
│       └── globals.css
└── ...
```

**_app.tsx の設定:**
```tsx
// src/pages/_app.tsx
import type { AppProps } from "next/app"
import "@/styles/globals.css"

export default function App({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />
}
```

### Vite + React

```bash
# プロジェクト作成
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install

# Tailwind CSS インストール
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# shadcn/ui初期化
npx shadcn-ui@latest init
```

**vite.config.ts:**
```typescript
import path from "path"
import react from "@vitejs/plugin-react"
import { defineConfig } from "vite"

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
})
```

**tsconfig.json:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### Remix

```bash
# プロジェクト作成
npx create-remix@latest my-app
cd my-app

# Tailwind CSS インストール
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# shadcn/ui初期化
npx shadcn-ui@latest init
```

**remix.config.js:**
```javascript
/** @type {import('@remix-run/dev').AppConfig} */
export default {
  tailwind: true,
  // その他の設定...
}
```

### Gatsby

```bash
# プロジェクト作成
npm init gatsby
cd my-app

# Tailwind CSS インストール
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# shadcn/ui初期化
npx shadcn-ui@latest init
```

## ⚙️ 設定ファイルの詳細

### components.json

shadcn/uiの設定ファイル。コンポーネントの生成場所やスタイルを定義します。

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/app/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

**設定項目の説明:**

| 項目 | 説明 | 値 |
|------|------|-----|
| style | UIスタイル | "default" or "new-york" |
| rsc | React Server Components | true/false |
| tsx | TypeScript使用 | true/false |
| tailwind.config | Tailwind設定ファイルのパス | 文字列 |
| tailwind.css | グローバルCSSのパス | 文字列 |
| tailwind.baseColor | ベースカラー | "slate", "gray", "zinc", "neutral", "stone" |
| tailwind.cssVariables | CSS変数を使用 | true/false |
| tailwind.prefix | クラスプレフィックス | 文字列（例: "tw-"） |
| aliases.components | コンポーネントのエイリアス | パス |
| aliases.utils | ユーティリティのエイリアス | パス |

### tailwind.config.ts

Tailwind CSSの設定ファイル。デザイントークンやプラグインを定義します。

```typescript
import type { Config } from "tailwindcss"

const config = {
  darkMode: ["class"],
  content: [
    './pages/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
    './app/**/*.{ts,tsx}',
    './src/**/*.{ts,tsx}',
  ],
  prefix: "",
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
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
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
} satisfies Config

export default config
```

**カスタマイズ例:**

```typescript
// カスタムカラーの追加
theme: {
  extend: {
    colors: {
      brand: {
        50: '#f0f9ff',
        100: '#e0f2fe',
        // ... 他の色相
        900: '#0c4a6e',
      },
    },
  },
}

// カスタムスペーシングの追加
theme: {
  extend: {
    spacing: {
      '128': '32rem',
      '144': '36rem',
    },
  },
}

// カスタムフォントの追加
theme: {
  extend: {
    fontFamily: {
      sans: ['Inter', 'sans-serif'],
      mono: ['Fira Code', 'monospace'],
    },
  },
}
```

### globals.css

グローバルスタイルとCSS変数を定義します。

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* ライトモードの色 */
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;

    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;

    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;

    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;

    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;

    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;

    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;

    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;

    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;

    --radius: 0.5rem;
  }

  .dark {
    /* ダークモードの色 */
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;

    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;

    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;

    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;

    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;

    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;

    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;

    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}

/* カスタムユーティリティ */
@layer utilities {
  .text-balance {
    text-wrap: balance;
  }
}
```

## 🔧 ユーティリティ関数

### lib/utils.ts

```typescript
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// 追加のユーティリティ関数例

/**
 * 日付をフォーマット
 */
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat("ja-JP", {
    year: "numeric",
    month: "long",
    day: "numeric",
  }).format(date)
}

/**
 * 数値をフォーマット
 */
export function formatNumber(num: number): string {
  return new Intl.NumberFormat("ja-JP").format(num)
}

/**
 * 通貨をフォーマット
 */
export function formatCurrency(amount: number): string {
  return new Intl.NumberFormat("ja-JP", {
    style: "currency",
    currency: "JPY",
  }).format(amount)
}

/**
 * 文字列を切り詰める
 */
export function truncate(str: string, length: number): string {
  if (str.length <= length) return str
  return str.slice(0, length) + "..."
}

/**
 * sleep関数
 */
export function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => setTimeout(resolve, ms))
}

/**
 * ランダムなIDを生成
 */
export function generateId(): string {
  return Math.random().toString(36).substring(2, 9)
}
```

## 📦 パッケージ構成

### 必須パッケージ

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "tailwindcss": "^3.4.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "typescript": "^5.0.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0"
  }
}
```

### 推奨パッケージ

```json
{
  "dependencies": {
    // アイコン
    "lucide-react": "^0.290.0",

    // フォーム
    "react-hook-form": "^7.48.0",
    "@hookform/resolvers": "^3.3.0",
    "zod": "^3.22.0",

    // 日付
    "date-fns": "^2.30.0",

    // アニメーション
    "framer-motion": "^10.16.0",

    // 状態管理
    "zustand": "^4.4.0",

    // ダークモード (Next.js)
    "next-themes": "^0.2.1"
  }
}
```

## 🎨 テーマ設定

### next-themesの設定（Next.js）

```bash
npm install next-themes
```

**Providerの作成:**
```tsx
// src/components/theme-provider.tsx
"use client"

import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"
import { type ThemeProviderProps } from "next-themes/dist/types"

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}
```

**layoutに追加:**
```tsx
// src/app/layout.tsx
import { ThemeProvider } from "@/components/theme-provider"

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja" suppressHydrationWarning>
      <body>
        <ThemeProvider
          attribute="class"
          defaultTheme="system"
          enableSystem
          disableTransitionOnChange
        >
          {children}
        </ThemeProvider>
      </body>
    </html>
  )
}
```

**テーマ切り替えボタン:**
```tsx
// src/components/theme-toggle.tsx
"use client"

import { Moon, Sun } from "lucide-react"
import { useTheme } from "next-themes"
import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"

export function ThemeToggle() {
  const { setTheme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
          <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
          <span className="sr-only">テーマを切り替え</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          ライト
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          ダーク
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          システム
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

## 🚀 開発環境の最適化

### ESLint設定

```json
{
  "extends": [
    "next/core-web-vitals",
    "plugin:@typescript-eslint/recommended"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn"
  }
}
```

### Prettier設定

```json
{
  "semi": false,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

### VS Code設定

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "tailwindCSS.experimental.classRegex": [
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["cn\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"]
  ]
}
```

## 🎓 まとめ

プロジェクトセットアップのポイント：

1. **フレームワーク選択**: プロジェクトに適したフレームワークを選ぶ
2. **設定ファイル**: components.json、tailwind.config.tsを適切に設定
3. **ディレクトリ構造**: 保守しやすい構造を作る
4. **ユーティリティ**: 共通関数をまとめる
5. **開発環境**: ESLint、Prettierで品質を保つ

次のチャプターでは、カスタムコンポーネントの開発について学びます。

---

**次へ:** [第5章: カスタムコンポーネント開発](./05-custom-components.md)
