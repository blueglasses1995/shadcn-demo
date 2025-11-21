# 第3章: 実践的なハンズオン

## 📖 はじめに

このチャプターでは、shadcn/uiを使って実際にアプリケーションを構築します。タスク管理アプリを例に、実践的な開発フローを学びましょう。

## 🎯 作成するアプリケーション

**タスク管理アプリ「TaskMaster」**

機能:
- タスクの一覧表示
- タスクの追加・編集・削除
- タスクのステータス管理（未着手、進行中、完了）
- フィルタリングと検索
- ダークモード対応

使用するコンポーネント:
- Button
- Card
- Dialog
- Input
- Select
- Checkbox
- Badge
- Tabs
- DropdownMenu

## 🚀 プロジェクトのセットアップ

### Step 1: Next.js プロジェクトの作成

```bash
# Next.js プロジェクトを作成
npx create-next-app@latest taskmaster --typescript --tailwind --app

# プロジェクトディレクトリに移動
cd taskmaster
```

インストール時の選択:
```
✔ Would you like to use ESLint? Yes
✔ Would you like to use Tailwind CSS? Yes
✔ Would you like to use `src/` directory? Yes
✔ Would you like to use App Router? Yes
✔ Would you like to customize the default import alias? No
```

### Step 2: shadcn/ui の初期化

```bash
# shadcn/ui を初期化
npx shadcn-ui@latest init
```

設定の選択:
```
✔ Which style would you like to use? Default
✔ Which color would you like to use as base color? Slate
✔ Would you like to use CSS variables for colors? Yes
```

### Step 3: 必要なコンポーネントを追加

```bash
# 必要なコンポーネントをすべて追加
npx shadcn-ui@latest add button card dialog input label select checkbox badge tabs dropdown-menu
```

## 📁 プロジェクト構造

```
taskmaster/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/              # shadcn/ui コンポーネント
│   │   ├── task-list.tsx
│   │   ├── task-card.tsx
│   │   ├── task-dialog.tsx
│   │   └── task-filters.tsx
│   ├── lib/
│   │   └── utils.ts
│   └── types/
│       └── task.ts
├── package.json
└── tailwind.config.ts
```

## 💻 実装

### Step 1: 型定義

```typescript
// src/types/task.ts
export type TaskStatus = "todo" | "in-progress" | "done"

export interface Task {
  id: string
  title: string
  description: string
  status: TaskStatus
  createdAt: Date
  updatedAt: Date
}

export const taskStatusLabels: Record<TaskStatus, string> = {
  todo: "未着手",
  "in-progress": "進行中",
  done: "完了",
}

export const taskStatusColors: Record<TaskStatus, string> = {
  todo: "bg-gray-500",
  "in-progress": "bg-blue-500",
  done: "bg-green-500",
}
```

### Step 2: TaskCard コンポーネント

```tsx
// src/components/task-card.tsx
import { Task, taskStatusLabels, taskStatusColors } from "@/types/task"
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"
import { MoreVertical, Pencil, Trash2, CheckCircle } from "lucide-react"
import { formatDistanceToNow } from "date-fns"
import { ja } from "date-fns/locale"

interface TaskCardProps {
  task: Task
  onEdit: (task: Task) => void
  onDelete: (taskId: string) => void
  onStatusChange: (taskId: string, status: Task["status"]) => void
}

export function TaskCard({ task, onEdit, onDelete, onStatusChange }: TaskCardProps) {
  return (
    <Card className="hover:shadow-md transition-shadow">
      <CardHeader className="flex flex-row items-start justify-between space-y-0 pb-2">
        <div className="space-y-1 flex-1">
          <CardTitle className="text-lg">{task.title}</CardTitle>
          <CardDescription>
            {formatDistanceToNow(task.updatedAt, {
              addSuffix: true,
              locale: ja,
            })}
          </CardDescription>
        </div>
        <DropdownMenu>
          <DropdownMenuTrigger asChild>
            <Button variant="ghost" size="icon" className="h-8 w-8">
              <MoreVertical className="h-4 w-4" />
            </Button>
          </DropdownMenuTrigger>
          <DropdownMenuContent align="end">
            <DropdownMenuItem onClick={() => onEdit(task)}>
              <Pencil className="mr-2 h-4 w-4" />
              編集
            </DropdownMenuItem>
            <DropdownMenuItem
              onClick={() => onStatusChange(task.id, "done")}
              disabled={task.status === "done"}
            >
              <CheckCircle className="mr-2 h-4 w-4" />
              完了にする
            </DropdownMenuItem>
            <DropdownMenuItem
              onClick={() => onDelete(task.id)}
              className="text-destructive"
            >
              <Trash2 className="mr-2 h-4 w-4" />
              削除
            </DropdownMenuItem>
          </DropdownMenuContent>
        </DropdownMenu>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-muted-foreground">{task.description}</p>
      </CardContent>
      <CardFooter>
        <Badge
          className={taskStatusColors[task.status]}
          variant="default"
        >
          {taskStatusLabels[task.status]}
        </Badge>
      </CardFooter>
    </Card>
  )
}
```

### Step 3: TaskDialog コンポーネント（追加・編集用）

```tsx
// src/components/task-dialog.tsx
"use client"

import { useState, useEffect } from "react"
import { Task, TaskStatus, taskStatusLabels } from "@/types/task"
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"
import { Textarea } from "@/components/ui/textarea"

interface TaskDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  task?: Task
  onSave: (task: Omit<Task, "id" | "createdAt" | "updatedAt">) => void
}

export function TaskDialog({ open, onOpenChange, task, onSave }: TaskDialogProps) {
  const [title, setTitle] = useState("")
  const [description, setDescription] = useState("")
  const [status, setStatus] = useState<TaskStatus>("todo")

  useEffect(() => {
    if (task) {
      setTitle(task.title)
      setDescription(task.description)
      setStatus(task.status)
    } else {
      setTitle("")
      setDescription("")
      setStatus("todo")
    }
  }, [task, open])

  const handleSave = () => {
    if (!title.trim()) return

    onSave({
      title: title.trim(),
      description: description.trim(),
      status,
    })

    onOpenChange(false)
  }

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="sm:max-w-[525px]">
        <DialogHeader>
          <DialogTitle>
            {task ? "タスクを編集" : "新しいタスク"}
          </DialogTitle>
          <DialogDescription>
            {task
              ? "タスクの情報を編集します"
              : "新しいタスクを追加します"}
          </DialogDescription>
        </DialogHeader>
        <div className="grid gap-4 py-4">
          <div className="grid gap-2">
            <Label htmlFor="title">タイトル</Label>
            <Input
              id="title"
              value={title}
              onChange={(e) => setTitle(e.target.value)}
              placeholder="タスクのタイトルを入力"
            />
          </div>
          <div className="grid gap-2">
            <Label htmlFor="description">説明</Label>
            <Textarea
              id="description"
              value={description}
              onChange={(e) => setDescription(e.target.value)}
              placeholder="タスクの説明を入力"
              rows={4}
            />
          </div>
          <div className="grid gap-2">
            <Label htmlFor="status">ステータス</Label>
            <Select value={status} onValueChange={(value) => setStatus(value as TaskStatus)}>
              <SelectTrigger id="status">
                <SelectValue />
              </SelectTrigger>
              <SelectContent>
                {Object.entries(taskStatusLabels).map(([value, label]) => (
                  <SelectItem key={value} value={value}>
                    {label}
                  </SelectItem>
                ))}
              </SelectContent>
            </Select>
          </div>
        </div>
        <DialogFooter>
          <Button variant="outline" onClick={() => onOpenChange(false)}>
            キャンセル
          </Button>
          <Button onClick={handleSave} disabled={!title.trim()}>
            {task ? "更新" : "作成"}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

### Step 4: TaskFilters コンポーネント

```tsx
// src/components/task-filters.tsx
"use client"

import { TaskStatus, taskStatusLabels } from "@/types/task"
import { Input } from "@/components/ui/input"
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs"
import { Search } from "lucide-react"

interface TaskFiltersProps {
  searchTerm: string
  onSearchChange: (value: string) => void
  statusFilter: TaskStatus | "all"
  onStatusFilterChange: (value: TaskStatus | "all") => void
}

export function TaskFilters({
  searchTerm,
  onSearchChange,
  statusFilter,
  onStatusFilterChange,
}: TaskFiltersProps) {
  return (
    <div className="space-y-4">
      {/* 検索 */}
      <div className="relative">
        <Search className="absolute left-2 top-2.5 h-4 w-4 text-muted-foreground" />
        <Input
          placeholder="タスクを検索..."
          value={searchTerm}
          onChange={(e) => onSearchChange(e.target.value)}
          className="pl-8"
        />
      </div>

      {/* ステータスフィルター */}
      <Tabs value={statusFilter} onValueChange={(value) => onStatusFilterChange(value as TaskStatus | "all")}>
        <TabsList className="grid w-full grid-cols-4">
          <TabsTrigger value="all">すべて</TabsTrigger>
          <TabsTrigger value="todo">{taskStatusLabels.todo}</TabsTrigger>
          <TabsTrigger value="in-progress">{taskStatusLabels["in-progress"]}</TabsTrigger>
          <TabsTrigger value="done">{taskStatusLabels.done}</TabsTrigger>
        </TabsList>
      </Tabs>
    </div>
  )
}
```

### Step 5: メインページ

```tsx
// src/app/page.tsx
"use client"

import { useState } from "react"
import { Task, TaskStatus } from "@/types/task"
import { Button } from "@/components/ui/button"
import { TaskCard } from "@/components/task-card"
import { TaskDialog } from "@/components/task-dialog"
import { TaskFilters } from "@/components/task-filters"
import { Plus } from "lucide-react"

// サンプルデータ
const initialTasks: Task[] = [
  {
    id: "1",
    title: "shadcn/uiのドキュメントを読む",
    description: "shadcn/uiの基本的な使い方を学ぶ",
    status: "done",
    createdAt: new Date("2024-01-01"),
    updatedAt: new Date("2024-01-02"),
  },
  {
    id: "2",
    title: "タスク管理アプリを作る",
    description: "shadcn/uiを使ってタスク管理アプリを実装",
    status: "in-progress",
    createdAt: new Date("2024-01-03"),
    updatedAt: new Date("2024-01-03"),
  },
  {
    id: "3",
    title: "デザインシステムの構築",
    description: "プロジェクト全体で使用するデザインシステムを作成",
    status: "todo",
    createdAt: new Date("2024-01-04"),
    updatedAt: new Date("2024-01-04"),
  },
]

export default function Home() {
  const [tasks, setTasks] = useState<Task[]>(initialTasks)
  const [dialogOpen, setDialogOpen] = useState(false)
  const [editingTask, setEditingTask] = useState<Task | undefined>()
  const [searchTerm, setSearchTerm] = useState("")
  const [statusFilter, setStatusFilter] = useState<TaskStatus | "all">("all")

  // タスクの追加
  const handleAddTask = (taskData: Omit<Task, "id" | "createdAt" | "updatedAt">) => {
    const newTask: Task = {
      ...taskData,
      id: Date.now().toString(),
      createdAt: new Date(),
      updatedAt: new Date(),
    }
    setTasks([newTask, ...tasks])
  }

  // タスクの編集
  const handleEditTask = (taskData: Omit<Task, "id" | "createdAt" | "updatedAt">) => {
    if (!editingTask) return

    setTasks(
      tasks.map((task) =>
        task.id === editingTask.id
          ? {
              ...task,
              ...taskData,
              updatedAt: new Date(),
            }
          : task
      )
    )
    setEditingTask(undefined)
  }

  // タスクの削除
  const handleDeleteTask = (taskId: string) => {
    setTasks(tasks.filter((task) => task.id !== taskId))
  }

  // ステータスの変更
  const handleStatusChange = (taskId: string, status: TaskStatus) => {
    setTasks(
      tasks.map((task) =>
        task.id === taskId
          ? { ...task, status, updatedAt: new Date() }
          : task
      )
    )
  }

  // タスクのフィルタリング
  const filteredTasks = tasks.filter((task) => {
    const matchesSearch =
      task.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
      task.description.toLowerCase().includes(searchTerm.toLowerCase())

    const matchesStatus =
      statusFilter === "all" || task.status === statusFilter

    return matchesSearch && matchesStatus
  })

  // タスク数の集計
  const taskCounts = {
    all: tasks.length,
    todo: tasks.filter((t) => t.status === "todo").length,
    "in-progress": tasks.filter((t) => t.status === "in-progress").length,
    done: tasks.filter((t) => t.status === "done").length,
  }

  return (
    <main className="container mx-auto py-10 px-4">
      {/* ヘッダー */}
      <div className="flex items-center justify-between mb-8">
        <div>
          <h1 className="text-4xl font-bold tracking-tight">TaskMaster</h1>
          <p className="text-muted-foreground mt-2">
            shadcn/uiで作るタスク管理アプリ
          </p>
        </div>
        <Button
          onClick={() => {
            setEditingTask(undefined)
            setDialogOpen(true)
          }}
          size="lg"
        >
          <Plus className="mr-2 h-4 w-4" />
          新規タスク
        </Button>
      </div>

      {/* 統計情報 */}
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4 mb-8">
        <div className="bg-card rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">すべて</p>
          <p className="text-2xl font-bold">{taskCounts.all}</p>
        </div>
        <div className="bg-card rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">未着手</p>
          <p className="text-2xl font-bold">{taskCounts.todo}</p>
        </div>
        <div className="bg-card rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">進行中</p>
          <p className="text-2xl font-bold">{taskCounts["in-progress"]}</p>
        </div>
        <div className="bg-card rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">完了</p>
          <p className="text-2xl font-bold">{taskCounts.done}</p>
        </div>
      </div>

      {/* フィルター */}
      <div className="mb-8">
        <TaskFilters
          searchTerm={searchTerm}
          onSearchChange={setSearchTerm}
          statusFilter={statusFilter}
          onStatusFilterChange={setStatusFilter}
        />
      </div>

      {/* タスクリスト */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {filteredTasks.length === 0 ? (
          <div className="col-span-full text-center py-12">
            <p className="text-muted-foreground">
              {searchTerm || statusFilter !== "all"
                ? "該当するタスクが見つかりません"
                : "タスクがありません。新規タスクを作成してください。"}
            </p>
          </div>
        ) : (
          filteredTasks.map((task) => (
            <TaskCard
              key={task.id}
              task={task}
              onEdit={(task) => {
                setEditingTask(task)
                setDialogOpen(true)
              }}
              onDelete={handleDeleteTask}
              onStatusChange={handleStatusChange}
            />
          ))
        )}
      </div>

      {/* ダイアログ */}
      <TaskDialog
        open={dialogOpen}
        onOpenChange={setDialogOpen}
        task={editingTask}
        onSave={editingTask ? handleEditTask : handleAddTask}
      />
    </main>
  )
}
```

### Step 6: グローバルスタイルの調整

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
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
```

## 🎨 拡張機能の追加

### ダークモード切り替え

```tsx
// src/components/theme-toggle.tsx
"use client"

import { Moon, Sun } from "lucide-react"
import { useTheme } from "next-themes"
import { Button } from "@/components/ui/button"

export function ThemeToggle() {
  const { theme, setTheme } = useTheme()

  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === "dark" ? "light" : "dark")}
    >
      <Sun className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
      <span className="sr-only">テーマ切り替え</span>
    </Button>
  )
}
```

### LocalStorageへの保存

```tsx
// src/hooks/use-local-storage.ts
import { useState, useEffect } from "react"

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(initialValue)

  useEffect(() => {
    const item = window.localStorage.getItem(key)
    if (item) {
      setValue(JSON.parse(item))
    }
  }, [key])

  const setStoredValue = (newValue: T) => {
    setValue(newValue)
    window.localStorage.setItem(key, JSON.stringify(newValue))
  }

  return [value, setStoredValue] as const
}

// page.tsx で使用
const [tasks, setTasks] = useLocalStorage<Task[]>("tasks", initialTasks)
```

## 🧪 テストの追加

```typescript
// __tests__/task-card.test.tsx
import { render, screen, fireEvent } from "@testing-library/react"
import { TaskCard } from "@/components/task-card"
import { Task } from "@/types/task"

const mockTask: Task = {
  id: "1",
  title: "テストタスク",
  description: "これはテスト用のタスクです",
  status: "todo",
  createdAt: new Date(),
  updatedAt: new Date(),
}

describe("TaskCard", () => {
  it("タスク情報が表示される", () => {
    const onEdit = jest.fn()
    const onDelete = jest.fn()
    const onStatusChange = jest.fn()

    render(
      <TaskCard
        task={mockTask}
        onEdit={onEdit}
        onDelete={onDelete}
        onStatusChange={onStatusChange}
      />
    )

    expect(screen.getByText("テストタスク")).toBeInTheDocument()
    expect(screen.getByText("これはテスト用のタスクです")).toBeInTheDocument()
  })

  it("削除ボタンがクリックされる", () => {
    const onEdit = jest.fn()
    const onDelete = jest.fn()
    const onStatusChange = jest.fn()

    render(
      <TaskCard
        task={mockTask}
        onEdit={onEdit}
        onDelete={onDelete}
        onStatusChange={onStatusChange}
      />
    )

    // ドロップダウンメニューを開く
    const menuButton = screen.getByRole("button")
    fireEvent.click(menuButton)

    // 削除ボタンをクリック
    const deleteButton = screen.getByText("削除")
    fireEvent.click(deleteButton)

    expect(onDelete).toHaveBeenCalledWith("1")
  })
})
```

## 🚀 実行とビルド

```bash
# 開発サーバーの起動
npm run dev

# ビルド
npm run build

# 本番環境で実行
npm start
```

## 🎓 学んだこと

このハンズオンを通じて、以下を学びました：

1. **プロジェクトセットアップ**: shadcn/uiの初期化と設定
2. **コンポーネント設計**: 再利用可能なコンポーネントの作成
3. **状態管理**: Reactのstateを使ったデータ管理
4. **UIパターン**: カード、ダイアログ、フィルターなどの実装
5. **型安全性**: TypeScriptによる堅牢な開発
6. **ユーザー体験**: 検索、フィルタリング、CRUD操作

## 🔄 さらなる拡張アイデア

1. **ドラッグ&ドロップ**: タスクの並び替え
2. **タグ機能**: タスクにタグを付けて分類
3. **期限管理**: 期限を設定してアラート
4. **優先度**: タスクに優先度を設定
5. **サブタスク**: タスクの階層化
6. **統計グラフ**: 完了率などの可視化
7. **エクスポート**: CSV、JSONでのエクスポート
8. **バックエンド連携**: API経由でのデータ永続化

次のチャプターでは、より詳細なプロジェクトセットアップについて学びます。

---

**次へ:** [第4章: プロジェクトセットアップ詳細](./04-project-setup.md)
