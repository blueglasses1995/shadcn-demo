# 第2章: shadcn/uiを使ったReactコンポーネント開発

## 📖 はじめに

このチャプターでは、shadcn/uiを使った実践的なReactコンポーネント開発について学びます。基本的な使い方から高度なカスタマイズまで、実際のコード例とともに解説します。

## 🚀 コンポーネントの追加

### CLIを使った追加

shadcn/uiの最も基本的な操作は、コンポーネントをプロジェクトに追加することです。

```bash
# 単一のコンポーネントを追加
npx shadcn-ui@latest add button

# 複数のコンポーネントを同時に追加
npx shadcn-ui@latest add button card dialog

# すべてのコンポーネントを追加
npx shadcn-ui@latest add --all
```

### 追加されるもの

コンポーネントを追加すると、以下が自動的に行われます：

1. **コンポーネントファイルの作成**
```
components/
  ui/
    button.tsx        # コンポーネント本体
```

2. **依存関係のインストール**
```json
// package.json に追加される
{
  "dependencies": {
    "@radix-ui/react-slot": "^1.0.2",
    "class-variance-authority": "^0.7.0"
  }
}
```

3. **型定義の更新**（必要に応じて）

## 🎨 基本的な使い方

### Button コンポーネント

```tsx
import { Button } from "@/components/ui/button"

export function BasicButtonExample() {
  return (
    <div className="space-x-4">
      {/* デフォルトボタン */}
      <Button>デフォルト</Button>

      {/* バリアントの使用 */}
      <Button variant="destructive">削除</Button>
      <Button variant="outline">アウトライン</Button>
      <Button variant="secondary">セカンダリ</Button>
      <Button variant="ghost">ゴースト</Button>
      <Button variant="link">リンク</Button>

      {/* サイズの変更 */}
      <Button size="sm">小</Button>
      <Button size="default">通常</Button>
      <Button size="lg">大</Button>
      <Button size="icon">
        <IconPlus />
      </Button>

      {/* 無効化 */}
      <Button disabled>無効</Button>

      {/* ローディング状態 */}
      <Button disabled>
        <IconLoader className="mr-2 h-4 w-4 animate-spin" />
        読込中...
      </Button>
    </div>
  )
}
```

### Card コンポーネント

```tsx
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"
import { Button } from "@/components/ui/button"

export function CardExample() {
  return (
    <Card className="w-[350px]">
      <CardHeader>
        <CardTitle>通知設定</CardTitle>
        <CardDescription>
          通知の受け取り方法を選択してください
        </CardDescription>
      </CardHeader>
      <CardContent>
        <div className="grid w-full items-center gap-4">
          {/* コンテンツ */}
        </div>
      </CardContent>
      <CardFooter className="flex justify-between">
        <Button variant="outline">キャンセル</Button>
        <Button>保存</Button>
      </CardFooter>
    </Card>
  )
}
```

### Dialog コンポーネント

```tsx
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

export function DialogExample() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button variant="outline">プロフィール編集</Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>プロフィール編集</DialogTitle>
          <DialogDescription>
            プロフィール情報を変更します。完了したら保存ボタンをクリックしてください。
          </DialogDescription>
        </DialogHeader>
        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="name" className="text-right">
              名前
            </Label>
            <Input
              id="name"
              defaultValue="田中太郎"
              className="col-span-3"
            />
          </div>
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="username" className="text-right">
              ユーザー名
            </Label>
            <Input
              id="username"
              defaultValue="@tanaka"
              className="col-span-3"
            />
          </div>
        </div>
        <DialogFooter>
          <Button type="submit">変更を保存</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

## 🎯 コンポーネントのカスタマイズ

### 方法1: className を使った拡張

最もシンプルな方法は、`className` プロップを使ってスタイルを追加することです。

```tsx
import { Button } from "@/components/ui/button"

export function CustomButton() {
  return (
    <Button className="bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600">
      グラデーションボタン
    </Button>
  )
}
```

### 方法2: バリアントの追加

コンポーネントファイルを直接編集して、新しいバリアントを追加できます。

```tsx
// components/ui/button.tsx
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground",
        outline: "border border-input hover:bg-accent",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "underline-offset-4 hover:underline text-primary",

        // 🆕 新しいバリアントを追加
        success: "bg-green-500 text-white hover:bg-green-600",
        warning: "bg-yellow-500 text-white hover:bg-yellow-600",
        gradient: "bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",

        // 🆕 新しいサイズを追加
        xl: "h-14 rounded-md px-12 text-lg",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

// 使用例
<Button variant="success">成功</Button>
<Button variant="warning" size="xl">警告</Button>
<Button variant="gradient">グラデーション</Button>
```

### 方法3: 新しいpropsの追加

コンポーネントに新しい機能を追加できます。

```tsx
// components/ui/button.tsx
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
  // 🆕 新しいpropsを追加
  isLoading?: boolean
  leftIcon?: React.ReactNode
  rightIcon?: React.ReactNode
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({
    className,
    variant,
    size,
    asChild = false,
    isLoading = false,
    leftIcon,
    rightIcon,
    children,
    disabled,
    ...props
  }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        disabled={disabled || isLoading}
        {...props}
      >
        {isLoading && (
          <IconLoader className="mr-2 h-4 w-4 animate-spin" />
        )}
        {!isLoading && leftIcon && (
          <span className="mr-2">{leftIcon}</span>
        )}
        {children}
        {!isLoading && rightIcon && (
          <span className="ml-2">{rightIcon}</span>
        )}
      </Comp>
    )
  }
)

// 使用例
<Button isLoading>送信中...</Button>
<Button leftIcon={<IconSave />}>保存</Button>
<Button rightIcon={<IconArrowRight />}>次へ</Button>
```

## 🏗️ カスタムコンポーネントの作成

shadcn/uiのパターンを使って、独自のコンポーネントを作成できます。

### 例: ConfirmDialog コンポーネント

```tsx
// components/ui/confirm-dialog.tsx
import * as React from "react"
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog"
import { Button } from "@/components/ui/button"

export interface ConfirmDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description: string
  confirmText?: string
  cancelText?: string
  onConfirm: () => void | Promise<void>
  variant?: "default" | "destructive"
}

export function ConfirmDialog({
  open,
  onOpenChange,
  title,
  description,
  confirmText = "確認",
  cancelText = "キャンセル",
  onConfirm,
  variant = "default",
}: ConfirmDialogProps) {
  const [isLoading, setIsLoading] = React.useState(false)

  const handleConfirm = async () => {
    setIsLoading(true)
    try {
      await onConfirm()
      onOpenChange(false)
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{title}</DialogTitle>
          <DialogDescription>{description}</DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button
            variant="outline"
            onClick={() => onOpenChange(false)}
            disabled={isLoading}
          >
            {cancelText}
          </Button>
          <Button
            variant={variant}
            onClick={handleConfirm}
            disabled={isLoading}
          >
            {isLoading ? "処理中..." : confirmText}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}

// 使用例
export function ConfirmDialogExample() {
  const [open, setOpen] = React.useState(false)

  return (
    <>
      <Button onClick={() => setOpen(true)} variant="destructive">
        削除
      </Button>
      <ConfirmDialog
        open={open}
        onOpenChange={setOpen}
        title="本当に削除しますか？"
        description="この操作は取り消せません。本当に削除してもよろしいですか？"
        confirmText="削除する"
        cancelText="キャンセル"
        variant="destructive"
        onConfirm={async () => {
          // 削除処理
          await deleteItem()
        }}
      />
    </>
  )
}
```

### 例: DataTable コンポーネント

```tsx
// components/ui/data-table.tsx
import * as React from "react"
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"

export interface Column<T> {
  key: keyof T
  header: string
  render?: (value: T[keyof T], row: T) => React.ReactNode
}

export interface DataTableProps<T> {
  data: T[]
  columns: Column<T>[]
  searchKey?: keyof T
  onRowClick?: (row: T) => void
}

export function DataTable<T extends { id: string | number }>({
  data,
  columns,
  searchKey,
  onRowClick,
}: DataTableProps<T>) {
  const [searchTerm, setSearchTerm] = React.useState("")
  const [currentPage, setCurrentPage] = React.useState(1)
  const itemsPerPage = 10

  // フィルタリング
  const filteredData = React.useMemo(() => {
    if (!searchKey || !searchTerm) return data

    return data.filter((row) => {
      const value = row[searchKey]
      return String(value).toLowerCase().includes(searchTerm.toLowerCase())
    })
  }, [data, searchKey, searchTerm])

  // ページネーション
  const paginatedData = React.useMemo(() => {
    const startIndex = (currentPage - 1) * itemsPerPage
    return filteredData.slice(startIndex, startIndex + itemsPerPage)
  }, [filteredData, currentPage])

  const totalPages = Math.ceil(filteredData.length / itemsPerPage)

  return (
    <div className="space-y-4">
      {/* 検索 */}
      {searchKey && (
        <Input
          placeholder="検索..."
          value={searchTerm}
          onChange={(e) => {
            setSearchTerm(e.target.value)
            setCurrentPage(1)
          }}
          className="max-w-sm"
        />
      )}

      {/* テーブル */}
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            <TableRow>
              {columns.map((column) => (
                <TableHead key={String(column.key)}>
                  {column.header}
                </TableHead>
              ))}
            </TableRow>
          </TableHeader>
          <TableBody>
            {paginatedData.length === 0 ? (
              <TableRow>
                <TableCell
                  colSpan={columns.length}
                  className="h-24 text-center"
                >
                  データがありません
                </TableCell>
              </TableRow>
            ) : (
              paginatedData.map((row) => (
                <TableRow
                  key={row.id}
                  onClick={() => onRowClick?.(row)}
                  className={onRowClick ? "cursor-pointer" : ""}
                >
                  {columns.map((column) => (
                    <TableCell key={String(column.key)}>
                      {column.render
                        ? column.render(row[column.key], row)
                        : String(row[column.key])}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            )}
          </TableBody>
        </Table>
      </div>

      {/* ページネーション */}
      {totalPages > 1 && (
        <div className="flex items-center justify-between">
          <div className="text-sm text-muted-foreground">
            全 {filteredData.length} 件中 {((currentPage - 1) * itemsPerPage) + 1} - {Math.min(currentPage * itemsPerPage, filteredData.length)} 件を表示
          </div>
          <div className="flex items-center space-x-2">
            <Button
              variant="outline"
              size="sm"
              onClick={() => setCurrentPage((p) => Math.max(1, p - 1))}
              disabled={currentPage === 1}
            >
              前へ
            </Button>
            <div className="text-sm">
              {currentPage} / {totalPages}
            </div>
            <Button
              variant="outline"
              size="sm"
              onClick={() => setCurrentPage((p) => Math.min(totalPages, p + 1))}
              disabled={currentPage === totalPages}
            >
              次へ
            </Button>
          </div>
        </div>
      )}
    </div>
  )
}

// 使用例
interface User {
  id: number
  name: string
  email: string
  role: string
}

export function DataTableExample() {
  const users: User[] = [
    { id: 1, name: "田中太郎", email: "tanaka@example.com", role: "管理者" },
    { id: 2, name: "佐藤花子", email: "sato@example.com", role: "ユーザー" },
    // ... more users
  ]

  return (
    <DataTable
      data={users}
      columns={[
        { key: "name", header: "名前" },
        { key: "email", header: "メールアドレス" },
        {
          key: "role",
          header: "役割",
          render: (value) => (
            <span className={value === "管理者" ? "font-bold" : ""}>
              {value}
            </span>
          ),
        },
      ]}
      searchKey="name"
      onRowClick={(user) => console.log("Clicked:", user)}
    />
  )
}
```

## 🎨 スタイリングのベストプラクティス

### 1. CSS変数を活用する

```tsx
// components/ui/custom-card.tsx
export function CustomCard() {
  return (
    <div className="rounded-lg border bg-card text-card-foreground shadow-sm">
      {/* CSS変数（--card, --card-foreground）を使用 */}
      <div className="p-6">
        <h3 className="text-2xl font-bold">タイトル</h3>
        <p className="text-muted-foreground">説明文</p>
      </div>
    </div>
  )
}
```

### 2. cn() ヘルパーを使う

```tsx
import { cn } from "@/lib/utils"

export function ConditionalButton({ isActive, className, ...props }) {
  return (
    <button
      className={cn(
        // ベースクラス
        "px-4 py-2 rounded-md",
        // 条件付きクラス
        isActive ? "bg-blue-500 text-white" : "bg-gray-200 text-gray-700",
        // 外部から渡されたクラス
        className
      )}
      {...props}
    />
  )
}
```

### 3. レスポンシブデザイン

```tsx
export function ResponsiveLayout() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {/* モバイル: 1列, タブレット: 2列, デスクトップ: 3列 */}
      <Card>カード1</Card>
      <Card>カード2</Card>
      <Card>カード3</Card>
    </div>
  )
}
```

### 4. ダークモード対応

```tsx
export function DarkModeCard() {
  return (
    <div className="bg-white dark:bg-gray-800 text-black dark:text-white">
      {/* または CSS変数を使用 */}
      <div className="bg-background text-foreground">
        ライトモードとダークモードで自動切り替え
      </div>
    </div>
  )
}
```

## 🔧 状態管理との統合

### React Hook Form との統合

```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import * as z from "zod"
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"

// バリデーションスキーマ
const formSchema = z.object({
  username: z.string().min(2, {
    message: "ユーザー名は2文字以上である必要があります",
  }),
  email: z.string().email({
    message: "有効なメールアドレスを入力してください",
  }),
})

export function FormExample() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      username: "",
      email: "",
    },
  })

  function onSubmit(values: z.infer<typeof formSchema>) {
    console.log(values)
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-8">
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>ユーザー名</FormLabel>
              <FormControl>
                <Input placeholder="tanaka" {...field} />
              </FormControl>
              <FormDescription>
                これは公開されるユーザー名です
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>メールアドレス</FormLabel>
              <FormControl>
                <Input placeholder="tanaka@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">送信</Button>
      </form>
    </Form>
  )
}
```

### Zustand との統合

```tsx
import { create } from 'zustand'
import { Dialog, DialogContent } from "@/components/ui/dialog"
import { Button } from "@/components/ui/button"

// Zustand store
interface DialogStore {
  isOpen: boolean
  title: string
  content: string
  open: (title: string, content: string) => void
  close: () => void
}

const useDialogStore = create<DialogStore>((set) => ({
  isOpen: false,
  title: "",
  content: "",
  open: (title, content) => set({ isOpen: true, title, content }),
  close: () => set({ isOpen: false }),
}))

// グローバルダイアログコンポーネント
export function GlobalDialog() {
  const { isOpen, title, content, close } = useDialogStore()

  return (
    <Dialog open={isOpen} onOpenChange={close}>
      <DialogContent>
        <h2>{title}</h2>
        <p>{content}</p>
        <Button onClick={close}>閉じる</Button>
      </DialogContent>
    </Dialog>
  )
}

// 使用例
export function SomeComponent() {
  const { open } = useDialogStore()

  return (
    <Button
      onClick={() => open("確認", "この操作を実行しますか？")}
    >
      ダイアログを開く
    </Button>
  )
}
```

## 🎭 アニメーションの追加

### Framer Motion との統合

```tsx
import { motion } from "framer-motion"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"

export function AnimatedCard() {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.3 }}
    >
      <Card>
        <CardHeader>
          <CardTitle>アニメーション付きカード</CardTitle>
        </CardHeader>
        <CardContent>
          コンテンツがフェードインします
        </CardContent>
      </Card>
    </motion.div>
  )
}

// リストアニメーション
export function AnimatedList({ items }: { items: string[] }) {
  return (
    <div className="space-y-2">
      {items.map((item, index) => (
        <motion.div
          key={item}
          initial={{ opacity: 0, x: -20 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ delay: index * 0.1 }}
        >
          <Card>
            <CardContent className="p-4">{item}</CardContent>
          </Card>
        </motion.div>
      ))}
    </div>
  )
}
```

## 🧪 テスト

### React Testing Library でのテスト

```tsx
import { render, screen, fireEvent } from "@testing-library/react"
import { Button } from "@/components/ui/button"

describe("Button", () => {
  it("テキストが表示される", () => {
    render(<Button>クリック</Button>)
    expect(screen.getByText("クリック")).toBeInTheDocument()
  })

  it("クリックイベントが発火する", () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>クリック</Button>)

    fireEvent.click(screen.getByText("クリック"))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it("無効化されている時はクリックできない", () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick} disabled>クリック</Button>)

    fireEvent.click(screen.getByText("クリック"))
    expect(handleClick).not.toHaveBeenCalled()
  })

  it("バリアントが適用される", () => {
    const { container } = render(<Button variant="destructive">削除</Button>)
    const button = container.querySelector("button")

    expect(button).toHaveClass("bg-destructive")
  })
})
```

## 📚 実践的なパターン

### 1. コンポーネント合成

```tsx
import { Card, CardContent } from "@/components/ui/card"
import { Button } from "@/components/ui/button"
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar"

export function UserCard({ user }) {
  return (
    <Card>
      <CardContent className="pt-6">
        <div className="flex items-center space-x-4">
          <Avatar>
            <AvatarImage src={user.avatar} />
            <AvatarFallback>{user.name[0]}</AvatarFallback>
          </Avatar>
          <div className="flex-1">
            <h3 className="font-semibold">{user.name}</h3>
            <p className="text-sm text-muted-foreground">{user.email}</p>
          </div>
          <Button size="sm">フォロー</Button>
        </div>
      </CardContent>
    </Card>
  )
}
```

### 2. 条件付きレンダリング

```tsx
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert"
import { AlertCircle, CheckCircle, Info } from "lucide-react"

type AlertType = "error" | "success" | "info"

export function StatusAlert({ type, title, message }: {
  type: AlertType
  title: string
  message: string
}) {
  const icons = {
    error: AlertCircle,
    success: CheckCircle,
    info: Info,
  }

  const Icon = icons[type]

  return (
    <Alert variant={type === "error" ? "destructive" : "default"}>
      <Icon className="h-4 w-4" />
      <AlertTitle>{title}</AlertTitle>
      <AlertDescription>{message}</AlertDescription>
    </Alert>
  )
}
```

### 3. データ駆動UI

```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card"

const tabsConfig = [
  {
    value: "overview",
    label: "概要",
    title: "概要",
    description: "プロジェクトの概要を表示します",
    content: "概要コンテンツ",
  },
  {
    value: "analytics",
    label: "分析",
    title: "分析",
    description: "詳細な分析データ",
    content: "分析コンテンツ",
  },
  {
    value: "reports",
    label: "レポート",
    title: "レポート",
    description: "生成されたレポート",
    content: "レポートコンテンツ",
  },
]

export function DynamicTabs() {
  return (
    <Tabs defaultValue={tabsConfig[0].value} className="w-full">
      <TabsList>
        {tabsConfig.map((tab) => (
          <TabsTrigger key={tab.value} value={tab.value}>
            {tab.label}
          </TabsTrigger>
        ))}
      </TabsList>
      {tabsConfig.map((tab) => (
        <TabsContent key={tab.value} value={tab.value}>
          <Card>
            <CardHeader>
              <CardTitle>{tab.title}</CardTitle>
              <CardDescription>{tab.description}</CardDescription>
            </CardHeader>
            <CardContent>
              {tab.content}
            </CardContent>
          </Card>
        </TabsContent>
      ))}
    </Tabs>
  )
}
```

## 🎓 まとめ

shadcn/uiを使ったコンポーネント開発のポイント：

1. **基本を理解する**: まずは提供されているコンポーネントを使いこなす
2. **カスタマイズする**: 必要に応じてバリアントやpropsを追加
3. **合成する**: 既存のコンポーネントを組み合わせて新しいコンポーネントを作成
4. **パターンを守る**: shadcn/uiの設計パターンに従う
5. **型安全性**: TypeScriptを活用して堅牢なコンポーネントを作る

次のチャプターでは、実際に手を動かしてアプリケーションを作っていきます。

---

**次へ:** [第3章: 実践的なハンズオン](./03-hands-on.md)
