# 第5章: カスタムコンポーネント開発

## 📖 はじめに

このチャプターでは、shadcn/uiのパターンを使って独自のカスタムコンポーネントを開発する方法を学びます。実用的な例を通じて、再利用可能で保守しやすいコンポーネントの作り方を習得しましょう。

## 🎯 カスタムコンポーネント設計の原則

### 1. 単一責任の原則

各コンポーネントは1つの責務のみを持つべきです。

**悪い例:**
```tsx
// UserProfileCard - 多くの責務を持ちすぎている
function UserProfileCard() {
  return (
    <Card>
      {/* プロフィール表示 */}
      {/* フォロー機能 */}
      {/* メッセージ送信 */}
      {/* 設定変更 */}
    </Card>
  )
}
```

**良い例:**
```tsx
// 各機能を分離
function UserProfile({ user }) {
  return (
    <Card>
      <UserAvatar user={user} />
      <UserInfo user={user} />
      <UserActions user={user} />
    </Card>
  )
}
```

### 2. 構成可能性

コンポーネントは組み合わせて使えるように設計します。

```tsx
// 構成可能なModal
<Modal>
  <ModalTrigger>開く</ModalTrigger>
  <ModalContent>
    <ModalHeader>
      <ModalTitle>タイトル</ModalTitle>
    </ModalHeader>
    <ModalBody>内容</ModalBody>
    <ModalFooter>
      <Button>閉じる</Button>
    </ModalFooter>
  </ModalContent>
</Modal>
```

### 3. 型安全性

TypeScriptを活用して、型安全なコンポーネントを作ります。

```tsx
interface UserCardProps {
  user: {
    id: string
    name: string
    email: string
    avatar?: string
  }
  variant?: "default" | "compact" | "detailed"
  onFollow?: (userId: string) => void
}
```

## 🏗️ 実践: カスタムコンポーネントの作成

### 例1: EmptyState コンポーネント

データが空の時に表示するコンポーネント。

```tsx
// components/ui/empty-state.tsx
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"

const emptyStateVariants = cva(
  "flex flex-col items-center justify-center text-center",
  {
    variants: {
      size: {
        default: "py-12 px-4",
        sm: "py-8 px-4",
        lg: "py-16 px-4",
      },
    },
    defaultVariants: {
      size: "default",
    },
  }
)

export interface EmptyStateProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof emptyStateVariants> {
  icon?: React.ReactNode
  title: string
  description?: string
  action?: {
    label: string
    onClick: () => void
  }
}

export function EmptyState({
  className,
  size,
  icon,
  title,
  description,
  action,
  ...props
}: EmptyStateProps) {
  return (
    <div
      className={cn(emptyStateVariants({ size, className }))}
      {...props}
    >
      {icon && (
        <div className="mb-4 text-muted-foreground">
          {icon}
        </div>
      )}
      <h3 className="text-lg font-semibold">{title}</h3>
      {description && (
        <p className="mt-2 text-sm text-muted-foreground max-w-md">
          {description}
        </p>
      )}
      {action && (
        <Button
          onClick={action.onClick}
          className="mt-4"
        >
          {action.label}
        </Button>
      )}
    </div>
  )
}

// 使用例
import { FileX } from "lucide-react"

function TaskList({ tasks }) {
  if (tasks.length === 0) {
    return (
      <EmptyState
        icon={<FileX className="h-12 w-12" />}
        title="タスクがありません"
        description="新しいタスクを作成して始めましょう"
        action={{
          label: "タスクを作成",
          onClick: () => console.log("Create task"),
        }}
      />
    )
  }

  return <div>{/* タスクリスト */}</div>
}
```

### 例2: LoadingSpinner コンポーネント

ローディング状態を表示するコンポーネント。

```tsx
// components/ui/loading-spinner.tsx
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

const spinnerVariants = cva(
  "animate-spin rounded-full border-2 border-current border-t-transparent",
  {
    variants: {
      size: {
        sm: "h-4 w-4",
        default: "h-6 w-6",
        lg: "h-8 w-8",
        xl: "h-12 w-12",
      },
      variant: {
        default: "text-primary",
        secondary: "text-secondary",
        muted: "text-muted-foreground",
      },
    },
    defaultVariants: {
      size: "default",
      variant: "default",
    },
  }
)

export interface LoadingSpinnerProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof spinnerVariants> {
  label?: string
}

export function LoadingSpinner({
  className,
  size,
  variant,
  label,
  ...props
}: LoadingSpinnerProps) {
  return (
    <div className="flex flex-col items-center gap-2" {...props}>
      <div
        className={cn(spinnerVariants({ size, variant, className }))}
        role="status"
        aria-label={label || "読み込み中"}
      >
        <span className="sr-only">{label || "読み込み中"}</span>
      </div>
      {label && (
        <p className="text-sm text-muted-foreground">{label}</p>
      )}
    </div>
  )
}

// 使用例
function MyComponent() {
  const [isLoading, setIsLoading] = React.useState(true)

  if (isLoading) {
    return <LoadingSpinner size="lg" label="データを読み込んでいます..." />
  }

  return <div>{/* コンテンツ */}</div>
}
```

### 例3: StatusBadge コンポーネント

ステータスを表示するバッジコンポーネント。

```tsx
// components/ui/status-badge.tsx
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"
import { Badge } from "@/components/ui/badge"
import { Circle } from "lucide-react"

const statusBadgeVariants = cva(
  "inline-flex items-center gap-1.5",
  {
    variants: {
      status: {
        success: "bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200",
        warning: "bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-200",
        error: "bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200",
        info: "bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200",
        neutral: "bg-gray-100 text-gray-800 dark:bg-gray-900 dark:text-gray-200",
      },
    },
    defaultVariants: {
      status: "neutral",
    },
  }
)

const dotVariants = cva(
  "h-2 w-2 rounded-full",
  {
    variants: {
      status: {
        success: "fill-green-500 text-green-500",
        warning: "fill-yellow-500 text-yellow-500",
        error: "fill-red-500 text-red-500",
        info: "fill-blue-500 text-blue-500",
        neutral: "fill-gray-500 text-gray-500",
      },
    },
  }
)

export interface StatusBadgeProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof statusBadgeVariants> {
  children: React.ReactNode
  showDot?: boolean
}

export function StatusBadge({
  className,
  status,
  children,
  showDot = true,
  ...props
}: StatusBadgeProps) {
  return (
    <Badge
      className={cn(statusBadgeVariants({ status, className }))}
      variant="outline"
      {...props}
    >
      {showDot && <Circle className={dotVariants({ status })} />}
      {children}
    </Badge>
  )
}

// 使用例
function OrderStatus({ status }: { status: "pending" | "shipped" | "delivered" | "cancelled" }) {
  const statusConfig = {
    pending: { label: "処理中", status: "warning" as const },
    shipped: { label: "発送済み", status: "info" as const },
    delivered: { label: "配達完了", status: "success" as const },
    cancelled: { label: "キャンセル", status: "error" as const },
  }

  const config = statusConfig[status]

  return <StatusBadge status={config.status}>{config.label}</StatusBadge>
}
```

### 例4: FileUpload コンポーネント

ファイルアップロード機能を持つコンポーネント。

```tsx
// components/ui/file-upload.tsx
"use client"

import * as React from "react"
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
import { Upload, X, File } from "lucide-react"

export interface FileUploadProps
  extends Omit<React.InputHTMLAttributes<HTMLInputElement>, "onChange"> {
  onChange?: (files: File[]) => void
  maxFiles?: number
  maxSize?: number // bytes
  allowedTypes?: string[]
}

export function FileUpload({
  className,
  onChange,
  maxFiles = 1,
  maxSize = 5 * 1024 * 1024, // 5MB
  allowedTypes,
  ...props
}: FileUploadProps) {
  const [files, setFiles] = React.useState<File[]>([])
  const [isDragging, setIsDragging] = React.useState(false)
  const inputRef = React.useRef<HTMLInputElement>(null)

  const handleFiles = (newFiles: FileList | null) => {
    if (!newFiles) return

    const validFiles: File[] = []

    Array.from(newFiles).forEach((file) => {
      // サイズチェック
      if (file.size > maxSize) {
        alert(`${file.name} is too large. Maximum size is ${maxSize / 1024 / 1024}MB`)
        return
      }

      // タイプチェック
      if (allowedTypes && !allowedTypes.includes(file.type)) {
        alert(`${file.name} has an invalid type. Allowed types: ${allowedTypes.join(", ")}`)
        return
      }

      validFiles.push(file)
    })

    const updatedFiles = [...files, ...validFiles].slice(0, maxFiles)
    setFiles(updatedFiles)
    onChange?.(updatedFiles)
  }

  const removeFile = (index: number) => {
    const updatedFiles = files.filter((_, i) => i !== index)
    setFiles(updatedFiles)
    onChange?.(updatedFiles)
  }

  const handleDragOver = (e: React.DragEvent) => {
    e.preventDefault()
    setIsDragging(true)
  }

  const handleDragLeave = () => {
    setIsDragging(false)
  }

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault()
    setIsDragging(false)
    handleFiles(e.dataTransfer.files)
  }

  return (
    <div className={cn("space-y-4", className)}>
      {/* ドロップゾーン */}
      <div
        onDragOver={handleDragOver}
        onDragLeave={handleDragLeave}
        onDrop={handleDrop}
        className={cn(
          "border-2 border-dashed rounded-lg p-8 text-center cursor-pointer transition-colors",
          isDragging
            ? "border-primary bg-primary/5"
            : "border-border hover:border-primary/50"
        )}
        onClick={() => inputRef.current?.click()}
      >
        <Upload className="mx-auto h-12 w-12 text-muted-foreground mb-4" />
        <p className="text-sm text-muted-foreground mb-2">
          ファイルをドラッグ&ドロップ、またはクリックして選択
        </p>
        <p className="text-xs text-muted-foreground">
          最大 {maxFiles} ファイル、{maxSize / 1024 / 1024}MB まで
        </p>
        <input
          ref={inputRef}
          type="file"
          className="hidden"
          onChange={(e) => handleFiles(e.target.files)}
          multiple={maxFiles > 1}
          accept={allowedTypes?.join(",")}
          {...props}
        />
      </div>

      {/* ファイルリスト */}
      {files.length > 0 && (
        <div className="space-y-2">
          {files.map((file, index) => (
            <div
              key={index}
              className="flex items-center justify-between p-3 bg-muted rounded-lg"
            >
              <div className="flex items-center gap-3">
                <File className="h-5 w-5 text-muted-foreground" />
                <div>
                  <p className="text-sm font-medium">{file.name}</p>
                  <p className="text-xs text-muted-foreground">
                    {(file.size / 1024).toFixed(2)} KB
                  </p>
                </div>
              </div>
              <Button
                variant="ghost"
                size="icon"
                onClick={() => removeFile(index)}
              >
                <X className="h-4 w-4" />
              </Button>
            </div>
          ))}
        </div>
      )}
    </div>
  )
}

// 使用例
function UploadForm() {
  const handleFilesChange = (files: File[]) => {
    console.log("Selected files:", files)
  }

  return (
    <FileUpload
      onChange={handleFilesChange}
      maxFiles={3}
      maxSize={10 * 1024 * 1024} // 10MB
      allowedTypes={["image/png", "image/jpeg", "application/pdf"]}
    />
  )
}
```

### 例5: SearchableSelect コンポーネント

検索可能なセレクトコンポーネント。

```tsx
// components/ui/searchable-select.tsx
"use client"

import * as React from "react"
import { Check, ChevronsUpDown, Search } from "lucide-react"
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
import {
  Command,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
} from "@/components/ui/command"
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from "@/components/ui/popover"

export interface SearchableSelectOption {
  value: string
  label: string
}

export interface SearchableSelectProps {
  options: SearchableSelectOption[]
  value?: string
  onValueChange?: (value: string) => void
  placeholder?: string
  searchPlaceholder?: string
  emptyText?: string
  className?: string
}

export function SearchableSelect({
  options,
  value,
  onValueChange,
  placeholder = "選択してください",
  searchPlaceholder = "検索...",
  emptyText = "見つかりません",
  className,
}: SearchableSelectProps) {
  const [open, setOpen] = React.useState(false)
  const [searchTerm, setSearchTerm] = React.useState("")

  const selectedOption = options.find((option) => option.value === value)

  const filteredOptions = options.filter((option) =>
    option.label.toLowerCase().includes(searchTerm.toLowerCase())
  )

  return (
    <Popover open={open} onOpenChange={setOpen}>
      <PopoverTrigger asChild>
        <Button
          variant="outline"
          role="combobox"
          aria-expanded={open}
          className={cn("w-full justify-between", className)}
        >
          {selectedOption ? selectedOption.label : placeholder}
          <ChevronsUpDown className="ml-2 h-4 w-4 shrink-0 opacity-50" />
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-full p-0">
        <Command>
          <div className="flex items-center border-b px-3">
            <Search className="mr-2 h-4 w-4 shrink-0 opacity-50" />
            <input
              placeholder={searchPlaceholder}
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50"
            />
          </div>
          <CommandEmpty>{emptyText}</CommandEmpty>
          <CommandGroup className="max-h-64 overflow-auto">
            {filteredOptions.map((option) => (
              <CommandItem
                key={option.value}
                value={option.value}
                onSelect={() => {
                  onValueChange?.(option.value)
                  setOpen(false)
                  setSearchTerm("")
                }}
              >
                <Check
                  className={cn(
                    "mr-2 h-4 w-4",
                    value === option.value ? "opacity-100" : "opacity-0"
                  )}
                />
                {option.label}
              </CommandItem>
            ))}
          </CommandGroup>
        </Command>
      </PopoverContent>
    </Popover>
  )
}

// 使用例
function CountrySelector() {
  const [country, setCountry] = React.useState("")

  const countries = [
    { value: "jp", label: "日本" },
    { value: "us", label: "アメリカ" },
    { value: "uk", label: "イギリス" },
    { value: "fr", label: "フランス" },
    { value: "de", label: "ドイツ" },
    // ... more countries
  ]

  return (
    <SearchableSelect
      options={countries}
      value={country}
      onValueChange={setCountry}
      placeholder="国を選択"
      searchPlaceholder="国名で検索..."
    />
  )
}
```

## 🎨 高度なパターン

### Compound Components パターン

複雑なコンポーネントを小さな部品に分割します。

```tsx
// components/ui/feature-card.tsx
import * as React from "react"
import { cn } from "@/lib/utils"
import { Card } from "@/components/ui/card"

interface FeatureCardContextValue {
  variant: "default" | "highlighted"
}

const FeatureCardContext = React.createContext<FeatureCardContextValue>({
  variant: "default",
})

export interface FeatureCardProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: "default" | "highlighted"
}

export function FeatureCard({
  variant = "default",
  className,
  children,
  ...props
}: FeatureCardProps) {
  return (
    <FeatureCardContext.Provider value={{ variant }}>
      <Card
        className={cn(
          "p-6",
          variant === "highlighted" && "border-primary bg-primary/5",
          className
        )}
        {...props}
      >
        {children}
      </Card>
    </FeatureCardContext.Provider>
  )
}

export function FeatureCardIcon({ children }: { children: React.ReactNode }) {
  const { variant } = React.useContext(FeatureCardContext)

  return (
    <div
      className={cn(
        "inline-flex p-3 rounded-lg mb-4",
        variant === "highlighted"
          ? "bg-primary text-primary-foreground"
          : "bg-muted"
      )}
    >
      {children}
    </div>
  )
}

export function FeatureCardTitle({ children }: { children: React.ReactNode }) {
  return <h3 className="text-lg font-semibold mb-2">{children}</h3>
}

export function FeatureCardDescription({ children }: { children: React.ReactNode }) {
  return <p className="text-sm text-muted-foreground">{children}</p>
}

// 使用例
import { Zap } from "lucide-react"

function Features() {
  return (
    <div className="grid grid-cols-3 gap-4">
      <FeatureCard variant="highlighted">
        <FeatureCardIcon>
          <Zap className="h-6 w-6" />
        </FeatureCardIcon>
        <FeatureCardTitle>高速</FeatureCardTitle>
        <FeatureCardDescription>
          最適化されたパフォーマンス
        </FeatureCardDescription>
      </FeatureCard>

      <FeatureCard>
        {/* ... */}
      </FeatureCard>
    </div>
  )
}
```

### Render Props パターン

柔軟なレンダリング制御を可能にします。

```tsx
// components/ui/data-list.tsx
interface DataListProps<T> {
  data: T[]
  renderItem: (item: T, index: number) => React.ReactNode
  renderEmpty?: () => React.ReactNode
  renderLoading?: () => React.ReactNode
  isLoading?: boolean
  className?: string
}

export function DataList<T>({
  data,
  renderItem,
  renderEmpty,
  renderLoading,
  isLoading,
  className,
}: DataListProps<T>) {
  if (isLoading && renderLoading) {
    return <div className={className}>{renderLoading()}</div>
  }

  if (data.length === 0 && renderEmpty) {
    return <div className={className}>{renderEmpty()}</div>
  }

  return (
    <div className={className}>
      {data.map((item, index) => (
        <React.Fragment key={index}>
          {renderItem(item, index)}
        </React.Fragment>
      ))}
    </div>
  )
}

// 使用例
function UserList() {
  const users = [{ id: 1, name: "田中" }, { id: 2, name: "佐藤" }]

  return (
    <DataList
      data={users}
      renderItem={(user) => (
        <Card className="p-4">
          <h3>{user.name}</h3>
        </Card>
      )}
      renderEmpty={() => <EmptyState title="ユーザーがいません" />}
      renderLoading={() => <LoadingSpinner />}
      className="space-y-4"
    />
  )
}
```

## 🧪 コンポーネントのテスト

```tsx
// __tests__/empty-state.test.tsx
import { render, screen, fireEvent } from "@testing-library/react"
import { EmptyState } from "@/components/ui/empty-state"

describe("EmptyState", () => {
  it("タイトルと説明が表示される", () => {
    render(
      <EmptyState
        title="データなし"
        description="データが見つかりません"
      />
    )

    expect(screen.getByText("データなし")).toBeInTheDocument()
    expect(screen.getByText("データが見つかりません")).toBeInTheDocument()
  })

  it("アクションボタンがクリック可能", () => {
    const handleClick = jest.fn()

    render(
      <EmptyState
        title="データなし"
        action={{
          label: "追加",
          onClick: handleClick,
        }}
      />
    )

    fireEvent.click(screen.getByText("追加"))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
})
```

## 🎓 まとめ

カスタムコンポーネント開発のポイント：

1. **設計原則**: 単一責任、構成可能性、型安全性を重視
2. **CVAの活用**: バリアントで柔軟なスタイリング
3. **アクセシビリティ**: ARIA属性とキーボード操作
4. **テスト**: 振る舞いをテストで保証
5. **再利用性**: プロジェクト全体で使える設計

---

**次へ:** [第6章: テーマとスタイリング](./06-theming.md)
