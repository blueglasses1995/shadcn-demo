# 第6章: テーマとスタイリング

## 📖 はじめに

このチャプターでは、shadcn/uiのテーマシステムとスタイリング手法について深く学びます。カラースキームのカスタマイズ、ダークモードの実装、レスポンシブデザインのベストプラクティスを習得しましょう。

## 🎨 カラーシステム

### HSL色空間の理解

shadcn/uiはHSL（色相、彩度、明度）色空間を使用します。

```css
/* HSLの構造 */
hsl(色相, 彩度%, 明度%)

/* 例 */
hsl(221, 83%, 53%)  /* 青 */
hsl(142, 76%, 36%)  /* 緑 */
hsl(0, 84%, 60%)    /* 赤 */
```

**HSLの利点:**
- **直感的な調整**: 明度だけを変更してバリエーションを作成
- **一貫性**: 同じ色相で異なる明度のカラーセット
- **ダークモード**: 明度を反転させるだけで簡単に対応

### カラートークンの設計

```css
/* globals.css */
@layer base {
  :root {
    /* プライマリカラー */
    --primary: 221 83% 53%;
    --primary-foreground: 210 40% 98%;

    /* セカンダリカラー */
    --secondary: 210 40% 96%;
    --secondary-foreground: 222 47% 11%;

    /* アクセントカラー */
    --accent: 210 40% 96%;
    --accent-foreground: 222 47% 11%;

    /* 破壊的アクション */
    --destructive: 0 84% 60%;
    --destructive-foreground: 210 40% 98%;

    /* UI要素 */
    --border: 214 32% 91%;
    --input: 214 32% 91%;
    --ring: 222 84% 5%;

    /* 背景とテキスト */
    --background: 0 0% 100%;
    --foreground: 222 84% 5%;

    /* カードとポップオーバー */
    --card: 0 0% 100%;
    --card-foreground: 222 84% 5%;
    --popover: 0 0% 100%;
    --popover-foreground: 222 84% 5%;

    /* ミュート（控えめな要素） */
    --muted: 210 40% 96%;
    --muted-foreground: 215 16% 47%;

    /* ボーダー半径 */
    --radius: 0.5rem;
  }
}
```

### カスタムカラースキームの作成

**ブランドカラーの適用:**

```css
:root {
  /* あなたのブランドカラーに置き換え */
  --primary: 280 100% 70%;        /* パープル */
  --primary-foreground: 0 0% 100%;

  --secondary: 320 100% 65%;       /* ピンク */
  --secondary-foreground: 0 0% 100%;

  --accent: 200 100% 60%;          /* シアン */
  --accent-foreground: 0 0% 100%;
}
```

**グラデーションの使用:**

```tsx
function GradientButton() {
  return (
    <Button className="bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600">
      グラデーションボタン
    </Button>
  )
}
```

## 🌓 ダークモードの実装

### next-themesの設定

```bash
npm install next-themes
```

**Provider の設定:**

```tsx
// components/theme-provider.tsx
"use client"

import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"
import { type ThemeProviderProps } from "next-themes/dist/types"

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}
```

**Layout への組み込み:**

```tsx
// app/layout.tsx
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

### ダークモード用カラーの定義

```css
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222 84% 5%;
    /* ... 他のライトモードカラー */
  }

  .dark {
    --background: 222 84% 5%;
    --foreground: 210 40% 98%;

    --primary: 210 40% 98%;
    --primary-foreground: 222 47% 11%;

    --secondary: 217 33% 18%;
    --secondary-foreground: 210 40% 98%;

    --accent: 217 33% 18%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 63% 31%;
    --destructive-foreground: 210 40% 98%;

    --border: 217 33% 18%;
    --input: 217 33% 18%;
    --ring: 213 27% 84%;

    --card: 222 84% 5%;
    --card-foreground: 210 40% 98%;

    --popover: 222 84% 5%;
    --popover-foreground: 210 40% 98%;

    --muted: 217 33% 18%;
    --muted-foreground: 215 20% 65%;
  }
}
```

### テーマ切り替えコンポーネント

```tsx
// components/theme-toggle.tsx
"use client"

import * as React from "react"
import { Moon, Sun, Laptop } from "lucide-react"
import { useTheme } from "next-themes"
import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"

export function ThemeToggle() {
  const { setTheme, theme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
          <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
          <span className="sr-only">テーマ切り替え</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          <Sun className="mr-2 h-4 w-4" />
          ライト
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          <Moon className="mr-2 h-4 w-4" />
          ダーク
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          <Laptop className="mr-2 h-4 w-4" />
          システム
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

### ダークモード固有のスタイリング

```tsx
function ThemedCard() {
  return (
    <div className="bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-800">
      <h2 className="text-gray-900 dark:text-gray-100">タイトル</h2>
      <p className="text-gray-600 dark:text-gray-400">説明文</p>
    </div>
  )
}

// またはCSS変数を使用（推奨）
function ThemedCardWithVars() {
  return (
    <div className="bg-background border border-border">
      <h2 className="text-foreground">タイトル</h2>
      <p className="text-muted-foreground">説明文</p>
    </div>
  )
}
```

## 🎯 複数テーマの実装

### カスタムテーマの作成

```css
/* globals.css */

/* デフォルトテーマ */
:root {
  --primary: 221 83% 53%;
  /* ... */
}

/* ブルーテーマ */
[data-theme="blue"] {
  --primary: 221 83% 53%;
  --primary-foreground: 210 40% 98%;
  --accent: 199 89% 48%;
  /* ... */
}

/* グリーンテーマ */
[data-theme="green"] {
  --primary: 142 76% 36%;
  --primary-foreground: 356 29% 98%;
  --accent: 160 60% 45%;
  /* ... */
}

/* パープルテーマ */
[data-theme="purple"] {
  --primary: 262 83% 58%;
  --primary-foreground: 210 40% 98%;
  --accent: 280 100% 70%;
  /* ... */
}
```

**テーマセレクター:**

```tsx
// components/theme-selector.tsx
"use client"

import * as React from "react"
import { Check } from "lucide-react"
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

const themes = [
  { value: "default", label: "デフォルト", color: "bg-blue-500" },
  { value: "green", label: "グリーン", color: "bg-green-500" },
  { value: "purple", label: "パープル", color: "bg-purple-500" },
  { value: "orange", label: "オレンジ", color: "bg-orange-500" },
]

export function ThemeSelector() {
  const [theme, setTheme] = React.useState("default")

  React.useEffect(() => {
    document.documentElement.setAttribute("data-theme", theme)
  }, [theme])

  return (
    <div className="space-y-2">
      <label className="text-sm font-medium">カラーテーマ</label>
      <Select value={theme} onValueChange={setTheme}>
        <SelectTrigger className="w-[200px]">
          <SelectValue />
        </SelectTrigger>
        <SelectContent>
          {themes.map((t) => (
            <SelectItem key={t.value} value={t.value}>
              <div className="flex items-center gap-2">
                <div className={`h-4 w-4 rounded-full ${t.color}`} />
                {t.label}
              </div>
            </SelectItem>
          ))}
        </SelectContent>
      </Select>
    </div>
  )
}
```

## 📱 レスポンシブデザイン

### ブレークポイント

Tailwindのデフォルトブレークポイント:

```javascript
// tailwind.config.ts
theme: {
  screens: {
    'sm': '640px',   // モバイル（横向き）
    'md': '768px',   // タブレット
    'lg': '1024px',  // ノートPC
    'xl': '1280px',  // デスクトップ
    '2xl': '1536px', // 大画面
  }
}
```

### レスポンシブレイアウト

```tsx
function ResponsiveGrid() {
  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
      {/* モバイル: 1列, タブレット: 2列, PC: 3列, 大画面: 4列 */}
      <Card>カード1</Card>
      <Card>カード2</Card>
      <Card>カード3</Card>
      <Card>カード4</Card>
    </div>
  )
}

function ResponsiveText() {
  return (
    <h1 className="text-2xl sm:text-3xl md:text-4xl lg:text-5xl font-bold">
      レスポンシブなタイトル
    </h1>
  )
}

function ResponsiveSpacing() {
  return (
    <div className="p-4 sm:p-6 md:p-8 lg:p-12">
      {/* パディングがスクリーンサイズに応じて変化 */}
    </div>
  )
}
```

### Container の活用

```tsx
function ResponsiveContainer() {
  return (
    <div className="container mx-auto px-4">
      {/* 画面サイズに応じて最大幅が変化し、中央寄せされる */}
      <h1>コンテンツ</h1>
    </div>
  )
}

// tailwind.config.ts でカスタマイズ
theme: {
  container: {
    center: true,
    padding: {
      DEFAULT: '1rem',
      sm: '2rem',
      lg: '4rem',
      xl: '5rem',
      '2xl': '6rem',
    },
    screens: {
      '2xl': '1400px',
    },
  },
}
```

## 🎭 アニメーションとトランジション

### Tailwindのアニメーション

```tsx
function AnimatedComponents() {
  return (
    <>
      {/* フェードイン */}
      <div className="animate-in fade-in duration-500">
        フェードイン
      </div>

      {/* スライドイン */}
      <div className="animate-in slide-in-from-bottom-4 duration-500">
        下からスライドイン
      </div>

      {/* ホバーエフェクト */}
      <Button className="transition-all hover:scale-105 hover:shadow-lg">
        ホバーで拡大
      </Button>

      {/* ローディングスピナー */}
      <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-primary" />
    </>
  )
}
```

### カスタムアニメーション

```typescript
// tailwind.config.ts
theme: {
  extend: {
    keyframes: {
      "slide-in-right": {
        "0%": { transform: "translateX(100%)" },
        "100%": { transform: "translateX(0)" },
      },
      "bounce-in": {
        "0%": { transform: "scale(0.95)", opacity: "0" },
        "50%": { transform: "scale(1.05)" },
        "100%": { transform: "scale(1)", opacity: "1" },
      },
    },
    animation: {
      "slide-in-right": "slide-in-right 0.3s ease-out",
      "bounce-in": "bounce-in 0.5s ease-out",
    },
  },
}

// 使用例
function CustomAnimations() {
  return (
    <>
      <div className="animate-slide-in-right">
        右からスライド
      </div>
      <div className="animate-bounce-in">
        バウンス
      </div>
    </>
  )
}
```

## 🎨 高度なスタイリングテクニック

### グラスモーフィズム

```tsx
function GlassmorphismCard() {
  return (
    <div className="backdrop-blur-lg bg-white/30 dark:bg-black/30 border border-white/20 rounded-xl p-6 shadow-xl">
      <h2 className="text-xl font-bold">グラスモーフィズム</h2>
      <p className="text-muted-foreground">半透明の背景とぼかし効果</p>
    </div>
  )
}
```

### ニューモーフィズム

```tsx
function NeumorphismCard() {
  return (
    <div className="bg-gray-100 rounded-xl p-6 shadow-[8px_8px_16px_#d1d1d1,-8px_-8px_16px_#ffffff]">
      <h2 className="text-xl font-bold">ニューモーフィズム</h2>
      <p className="text-gray-600">柔らかな影の効果</p>
    </div>
  )
}
```

### グリッドレイアウトの活用

```tsx
function AdvancedGrid() {
  return (
    <div className="grid grid-cols-12 gap-4">
      {/* サイドバー */}
      <aside className="col-span-12 md:col-span-3 lg:col-span-2">
        サイドバー
      </aside>

      {/* メインコンテンツ */}
      <main className="col-span-12 md:col-span-9 lg:col-span-7">
        メインコンテンツ
      </main>

      {/* 右サイドバー（大画面のみ） */}
      <aside className="hidden lg:block lg:col-span-3">
        追加情報
      </aside>
    </div>
  )
}
```

## 🎨 デザイントークンの管理

### カスタムスペーシング

```typescript
// tailwind.config.ts
theme: {
  extend: {
    spacing: {
      '18': '4.5rem',
      '88': '22rem',
      '128': '32rem',
    },
  },
}
```

### カスタムフォント

```typescript
// tailwind.config.ts
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({ subsets: ['latin'] })
const robotoMono = Roboto_Mono({ subsets: ['latin'] })

// tailwind.config.ts
theme: {
  extend: {
    fontFamily: {
      sans: ['var(--font-inter)', 'sans-serif'],
      mono: ['var(--font-roboto-mono)', 'monospace'],
    },
  },
}
```

### カスタムシャドウ

```typescript
// tailwind.config.ts
theme: {
  extend: {
    boxShadow: {
      'soft': '0 2px 8px rgba(0, 0, 0, 0.05)',
      'medium': '0 4px 16px rgba(0, 0, 0, 0.1)',
      'hard': '0 8px 24px rgba(0, 0, 0, 0.15)',
      'glow': '0 0 20px rgba(59, 130, 246, 0.5)',
    },
  },
}
```

## 🎓 まとめ

テーマとスタイリングのポイント:

1. **カラーシステム**: HSL色空間とCSS変数の活用
2. **ダークモード**: next-themesで簡単に実装
3. **レスポンシブ**: モバイルファーストで設計
4. **アニメーション**: 適度なアニメーションでUXを向上
5. **カスタマイズ**: デザイントークンで一貫性を保つ

---

## 🎉 おわりに

このハンズオン教材を通じて、shadcn/uiの技術的原理から実践的な開発まで学びました。

**学んだこと:**
1. shadcn/uiの設計思想と技術スタック
2. Reactコンポーネント開発のベストプラクティス
3. 実践的なアプリケーション構築
4. プロジェクトのセットアップと設定
5. カスタムコンポーネントの開発
6. テーマシステムとスタイリング

**次のステップ:**
- 実際のプロジェクトでshadcn/uiを使用してみる
- 独自のコンポーネントライブラリを構築
- オープンソースプロジェクトに貢献
- コミュニティと知識を共有

Happy coding! 🚀
