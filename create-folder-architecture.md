# 📋 BÁO CÁO: KIẾN TRÚC TẠO FOLDER

## 🔍 PHÂN TÍCH HIỆN TRẠNG

### API có sẵn

**Endpoint:** `POST /api/Folder/create`

**Request body:**
```json
{
  "ownerId": "1",
  "parentId": "",
  "name": "string",
  "color": "#ffffff",
  "path": ""
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "2e9c05ec-5694-4e17-af7b-ef5038df9e0c",
    "ownerId": "1",
    "parentId": "",
    "name": "string",
    "color": "#ffffff",
    "path": "",
    "isStarred": false,
    "createAt": "2026-04-14T04:06:51.1416123Z",
    "updateAt": "2026-04-14T04:06:51.1416128Z",
    "isDeleted": false
  },
  "message": "Thêm thành công!!",
  "code": 0,
  "httpStatus": 200
}
```

### Cấu trúc hiện tại

#### ✅ Đã có sẵn:

1. **UI Menu Item** (`src/config/menu.tsx`):
   ```typescript
   {
     key: 'new-folder',
     label: 'Tạo thư mục mới',
     icon: <FolderAddOutlined />
   }
   ```

2. **Button Trigger** (`src/templates/Sider.tsx`):
   - Button "Thêm tài liệu" với Dropdown menu
   - Menu items: `itemsSider` (bao gồm "Tạo thư mục mới")

3. **Menu Click Handler** (`src/utils/menuUtils.ts`):
   - Function `handleMenuClick` đã có
   - ❌ **NHƯNG:** Chưa xử lý key `'new-folder'`
   - ✅ Chỉ xử lý: `upload`, `folder-upload`, `view-grid`, `view-list`

4. **Pattern tương tự** (`src/hooks/useFileUpload.tsx`):
   - Upload file: `trigger()` → file input → upload → invalidate cache
   - ❌ **LƯU Ý:** "Tải thư mục lên" chỉ upload files, KHÔNG tạo folder structure

5. **API stub** (`src/api/folder.ts`):
   ```typescript
   createFolderApi: async () => {}  // Chưa implement
   ```

6. **Các pattern đã hoàn thiện:**
   - Delete: Modal confirm → API → refresh (trong `fileUtils.ts`)
   - Upload: trigger → input → API → invalidate cache
   - Refresh: `queryClient.invalidateQueries({ queryKey: ['files'] })`

#### ❌ Chưa có:

1. Handler cho key `'new-folder'` trong `menuUtils.ts`
2. Logic tạo folder trong `folderUtils.ts` (file chưa tồn tại)
3. Implementation `createFolderApi` trong `folder.ts`
4. Cách lấy `parentId` từ breadcrumb context

---

## 💡 ĐỀ XUẤT KIẾN TRÚC TỐI ƯU

### 1. Tận dụng UI có sẵn

**✅ Vị trí: Button "Thêm tài liệu" trong Sider (đã có sẵn)**

```
Sider.tsx
  └─ Button "Thêm tài liệu" (Dropdown)
      ├─ Tạo thư mục mới (key: 'new-folder') ✅ UI có sẵn, cần implement logic
      ├─ ─────────────────
      ├─ Tải tài liệu lên (key: 'upload') ✅ Đã hoàn thiện
      └─ Tải thư mục lên (key: 'folder-upload') ✅ Đã có (chỉ upload files, không tạo folder)
```

**Lý do thiết kế này tốt:**
- ✅ UI đã có sẵn - không cần tạo mới
- ✅ Nhất quán với pattern upload hiện có
- ✅ Dễ phát hiện - nằm ở vị trí cố định trong Sider
- ✅ Theo chuẩn UX - các action tạo mới nằm cùng nhau

### 2. Luồng xử lý

```
User click "Thêm tài liệu" → Chọn "Tạo thư mục mới"
    ↓
Sider.tsx: onClick → handleMenuClick(key='new-folder', ...)
    ↓
menuUtils.ts: Kiểm tra key === 'new-folder' → gọi onCreateFolder()
    ↓
Sider.tsx: handleCreateFolderClick() được gọi
    ↓
Lấy parentId từ BreadcrumbContext (pathStack)
    ↓
folderUtils.handleCreateFolder(parentId, onSuccess)
    ↓
Modal.confirm hiển thị với Input nhập tên
    ↓
User nhập tên → Click "Tạo"
    ↓
Validate tên folder (không rỗng, trim whitespace)
    ↓
folderApi.createFolderApi({ name, parentId })
    ↓
API success → onSuccess() callback
    ↓
queryClient.invalidateQueries({ queryKey: ['files'] })
    ↓
React Query tự động refetch data
    ↓
FileCard hiển thị folder mới
```

**So sánh với pattern upload:**
```
Upload:  trigger() → input.click() → files → uploadFile() → invalidateQueries
Create:  onClick → handleMenuClick → Modal → createFolderApi() → invalidateQueries
```

**Điểm giống nhau:**
- Cùng trigger từ menu "Thêm tài liệu"
- Cùng dùng `queryClient.invalidateQueries`
- Cùng refresh tự động sau khi thành công

### 3. Cấu trúc code đề xuất

#### A. API Layer (`src/api/folder.ts`)

```typescript
createFolderApi: async (data: {
  name: string
  color?: string
  parentId?: number | null
}) => {
  const response = await axios.post(
    `${import.meta.env.VITE_BASE_URL}/Folder/create`,
    {
      ownerId: "1", // TODO: Lấy từ auth context
      parentId: data.parentId || "",
      name: data.name,
      color: data.color || "#ffffff",
      path: ""
    }
  )
  return response.data
}
```

#### B. Utils Layer (`src/utils/folderUtils.ts` - TẠO MỚI)

```typescript
import { Modal, Input } from 'antd'
import { createElement } from 'react'
import { FolderAddOutlined } from '@ant-design/icons'
import { folderApi } from '~/api/folder'

export const handleCreateFolder = async (
  parentId?: number | null,
  onSuccess?: () => void
) => {
  let folderName = ''

  Modal.confirm({
    title: 'Tạo thư mục mới',
    icon: createElement(FolderAddOutlined),
    content: createElement(Input, {
      placeholder: 'Nhập tên thư mục',
      maxLength: 100,
      autoFocus: true,
      onChange: (e: any) => {
        folderName = e.target.value
      }
    }),
    okText: 'Tạo',
    cancelText: 'Hủy',
    onOk: async () => {
      if (!folderName.trim()) {
        Modal.error({
          title: 'Lỗi',
          content: 'Tên thư mục không được để trống'
        })
        return Promise.reject()
      }

      try {
        await folderApi.createFolderApi({
          name: folderName.trim(),
          parentId
        })
        onSuccess?.()
      } catch (error) {
        console.error('Lỗi tạo folder:', error)
        Modal.error({
          title: 'Lỗi',
          content: 'Không thể tạo thư mục. Vui lòng thử lại sau.'
        })
        return Promise.reject()
      }
    }
  })
}
```

#### C. Component Layer

**menuUtils.ts (SỬA - Thêm xử lý key 'new-folder'):**
```typescript
import type { ViewMode } from '~/context/ViewContext'

// Xử lý thay đổi view
export const handleViewChange = (key: string, setView: (view: ViewMode) => void) => {
  if (key === 'view-grid') setView('grid')
  if (key === 'view-list') setView('list')
}

// Xử lý click menu
export const handleMenuClick = (
  key: string,
  setView: (view: ViewMode) => void,
  onUpload?: (folder?: boolean) => void,
  onCreateFolder?: () => void  // ← THÊM PARAM MỚI
) => {
  if (key === 'new-folder') return onCreateFolder?.()  // ← THÊM XỬ LÝ
  if (key === 'upload') return onUpload?.()
  if (key === 'folder-upload') return onUpload?.(true)
  if (key === 'view-grid' || key === 'view-list') handleViewChange(key, setView)
}
```

**Sider.tsx (SỬA - Wire up logic):**
```typescript
import { Layout, Button, Typography, Flex, Dropdown } from 'antd'
import { UploadOutlined } from '@ant-design/icons'
import { useQueryClient } from '@tanstack/react-query'  // ← THÊM

import { itemsSider } from '~/config/menu'
import { useView } from '~/context/ViewContext'
import { handleMenuClick } from '~/utils/menuUtils'
import { useFileUpload } from '~/hooks/useFileUpload'
import { useBreadcrumb } from '~/context/BreadcrumbContext'  // ← THÊM
import { handleCreateFolder } from '~/utils/folderUtils'  // ← THÊM
import MenuLayout from '~/templates/MenuLayout'

function Sider({ collapsed }: { collapsed: boolean }) {
  const { setView } = useView()
  const { trigger, inputElement } = useFileUpload()
  const queryClient = useQueryClient()  // ← THÊM
  const { pathStack } = useBreadcrumb()  // ← THÊM

  // ← THÊM HANDLER MỚI
  const handleCreateFolderClick = () => {
    const currentFolderId = pathStack[pathStack.length - 1]?.id
    handleCreateFolder(currentFolderId, () => {
      queryClient.invalidateQueries({ queryKey: ['files'] })
    })
  }

  return (
    <Layout.Sider
      trigger={null}
      collapsible
      width={250}
      collapsed={collapsed}
      style={{ backgroundColor: '#fff', borderRight: '1px solid #f0f0f0' }}
    >
      {inputElement}

      {/* ... Logo section ... */}

      <div style={{ padding: 16 }}>
        <Dropdown
          menu={{ 
            items: itemsSider, 
            onClick: ({ key }) => handleMenuClick(
              key, 
              setView, 
              trigger,
              handleCreateFolderClick  // ← TRUYỀN HANDLER MỚI
            ) 
          }}
          trigger={['click']}
          placement='bottomLeft'
          align={{ offset: [collapsed ? 60 : 230, -40] }}
        >
          <Button style={{ height: 40, width: '100%' }} type='primary' block icon={<UploadOutlined />}>
            {!collapsed && 'Thêm tài liệu'}
          </Button>
        </Dropdown>
      </div>

      <MenuLayout />
    </Layout.Sider>
  )
}

export default Sider
```

---

## 🎯 ƯU ĐIỂM KIẾN TRÚC NÀY

### 1. Tận dụng tối đa code hiện có
- ✅ UI menu "Tạo thư mục mới" đã có sẵn - không cần tạo mới
- ✅ Button "Thêm tài liệu" đã có - không cần thêm button
- ✅ Pattern `handleMenuClick` đã có - chỉ cần thêm 1 case
- ✅ Pattern `invalidateQueries` đã dùng trong upload - tái sử dụng

### 2. Nhất quán với pattern hiện có
- ✅ Giống upload: menu click → handler → API → invalidate cache
- ✅ Giống delete: Modal confirm → API call → callback
- ✅ Cùng dùng `queryClient.invalidateQueries({ queryKey: ['files'] })`
- ✅ Cùng pattern callback `onSuccess`

### 3. Separation of concerns rõ ràng
- **Sider.tsx:** UI trigger + wire up dependencies
- **menuUtils.ts:** Routing logic (phân luồng menu actions)
- **folderUtils.ts:** Business logic (Modal + validation + API call)
- **folder.ts:** Data layer (HTTP request)
- **React Query:** Cache management (auto refresh)

### 4. Tối thiểu thay đổi
- ✅ Chỉ sửa 2 files: `menuUtils.ts`, `Sider.tsx`
- ✅ Tạo 2 files mới: `folderUtils.ts`, implement `createFolderApi`
- ✅ Không sửa: FileCard, PersonalFolder, SubHeader, menu.tsx
- ✅ Ít rủi ro - không ảnh hưởng logic hiện tại

### 5. Dễ test và debug
- Mỗi layer có responsibility rõ ràng
- Có thể test từng function độc lập
- Error handling tập trung ở folderUtils
- Console log dễ trace flow

### 6. Dễ mở rộng sau này
- Thêm validation: sửa trong `folderUtils.ts`
- Thêm color picker: thêm vào Modal content
- Thêm description: thêm field trong Modal
- Nested folder: đã support qua `parentId`

---

## 📦 CÁC FILE CẦN TẠO/SỬA

### Tạo mới (2 files)
- ✨ `src/utils/folderUtils.ts` - Business logic create folder (Modal + validation)
- ✨ Implement `createFolderApi` trong `src/api/folder.ts` (function đã khai báo, cần implement body)

### Sửa (2 files)
- 🔧 `src/utils/menuUtils.ts` 
  - Thêm param `onCreateFolder?: () => void`
  - Thêm case `if (key === 'new-folder') return onCreateFolder?.()`
  
- 🔧 `src/templates/Sider.tsx`
  - Import: `useQueryClient`, `useBreadcrumb`, `handleCreateFolder`
  - Thêm function `handleCreateFolderClick`
  - Truyền `handleCreateFolderClick` vào `handleMenuClick`

### Không sửa (9 files)
- ✅ `src/components/FileCard.tsx` - Tự động hiển thị folder mới sau refetch
- ✅ `src/components/FileGridCard.tsx` - Không cần thay đổi
- ✅ `src/pages/PersonalFolder.tsx` - React Query tự động refetch
- ✅ `src/templates/SubHeader.tsx` - Không liên quan
- ✅ `src/context/BreadcrumbContext.tsx` - Chỉ đọc, không sửa
- ✅ `src/config/fileMenuItems.tsx` - Không liên quan
- ✅ `src/config/menu.tsx` - Menu item đã có sẵn
- ✅ `src/hooks/useFileUpload.tsx` - Không liên quan
- ✅ `src/utils/fileUtils.ts` - Không liên quan

### Tổng kết
- **Tạo mới:** 2 files (1 file hoàn toàn mới, 1 implement function có sẵn)
- **Sửa:** 2 files (thêm vài dòng code)
- **Không sửa:** 9 files
- **Tổng impact:** Rất thấp, ít rủi ro

---

## ⚠️ LƯU Ý QUAN TRỌNG

### 1. ParentId - Nested Folder Support
```typescript
// Trong Sider.tsx
const currentFolderId = pathStack[pathStack.length - 1]?.id

// Nếu pathStack rỗng → đang ở root → parentId = undefined
// Nếu pathStack có item → đang trong folder → parentId = currentFolderId
```

**Xử lý trong API:**
- Root folder: `parentId: ""` hoặc `null`
- Nested folder: `parentId: currentFolderId`

### 2. OwnerId - Authentication
```typescript
// Hiện tại hardcode
ownerId: "1"

// TODO: Lấy từ auth context khi có
ownerId: user?.id || "1"
```

### 3. "Tải thư mục lên" ≠ Tạo folder structure
**Hiện trạng:**
```typescript
// useFileUpload.tsx
trigger(folder = true) {
  // Chỉ set attribute để chọn folder
  fileInputRef.current.setAttribute('webkitdirectory', '')
  // Sau đó upload TỪNG FILE riêng lẻ
  // KHÔNG tạo folder structure trên server
}
```

**Kết luận:** "Tải thư mục lên" chỉ là cách chọn nhiều file từ 1 folder, không phải upload cấu trúc folder.

### 4. Validation cần thiết
```typescript
// Trong folderUtils.ts
if (!folderName.trim()) {
  Modal.error({ content: 'Tên thư mục không được để trống' })
  return Promise.reject()
}

// TODO: Thêm validation khác
// - Kiểm tra ký tự đặc biệt: /[<>:"/\\|?*]/
// - Kiểm tra tên trùng (cần API check)
// - Giới hạn độ dài: maxLength={100}
```

### 5. Error Handling
```typescript
try {
  await folderApi.createFolderApi(...)
  onSuccess?.()
} catch (error) {
  console.error('Lỗi tạo folder:', error)
  Modal.error({
    title: 'Lỗi',
    content: 'Không thể tạo thư mục. Vui lòng thử lại sau.'
  })
  return Promise.reject() // Giữ Modal mở nếu lỗi
}
```

### 6. Modal UX
```typescript
Modal.confirm({
  title: 'Tạo thư mục mới',
  icon: createElement(FolderAddOutlined),
  content: createElement(Input, {
    placeholder: 'Nhập tên thư mục',
    maxLength: 100,
    autoFocus: true,  // ← Quan trọng: tự động focus
    onChange: (e: any) => {
      folderName = e.target.value
    }
  }),
  okText: 'Tạo',
  cancelText: 'Hủy',
  onOk: async () => { ... }
})
```

### 7. React Query Cache
```typescript
// Sau khi tạo thành công
queryClient.invalidateQueries({ queryKey: ['files'] })

// React Query sẽ:
// 1. Đánh dấu cache cũ là stale
// 2. Tự động refetch nếu component đang active
// 3. PersonalFolder nhận data mới
// 4. FileCard render folder mới
```

---

## 🚀 ROADMAP TRIỂN KHAI

### Phase 1: MVP (Minimum Viable Product)
1. Implement `createFolderApi` trong `folder.ts`
2. Tạo `folderUtils.ts` với `handleCreateFolder`
3. Thêm button trong `SubHeader.tsx`
4. Test basic flow: tạo folder → refresh → hiển thị

### Phase 2: Enhancement
1. Thêm validation nâng cao
2. Thêm color picker
3. Thêm description field (optional)
4. Optimistic updates

### Phase 3: Advanced
1. Drag & drop để move folder
2. Bulk operations (tạo nhiều folder cùng lúc)
3. Template folders
4. Folder permissions

---

## 📊 SO SÁNH VỚI PATTERN UPLOAD HIỆN CÓ

| Khía cạnh | Upload File | Create Folder (Đề xuất) |
|-----------|-------------|-------------------------|
| **Trigger** | Button "Thêm tài liệu" → "Tải tài liệu lên" | Button "Thêm tài liệu" → "Tạo thư mục mới" |
| **Handler** | `menuUtils.handleMenuClick` → `trigger()` | `menuUtils.handleMenuClick` → `handleCreateFolder()` |
| **Input** | Hidden file input | Modal với Input |
| **Processing** | `useFileUpload` hook | `folderUtils.handleCreateFolder` |
| **API Call** | `uploadFile` → `confirmUrlFileApi` | `createFolderApi` |
| **Refresh** | `queryClient.invalidateQueries` | `queryClient.invalidateQueries` |
| **Location** | `Sider.tsx` + `useFileUpload.tsx` | `Sider.tsx` + `folderUtils.ts` |

**Kết luận:** Pattern hoàn toàn tương đồng, chỉ khác ở input method (file input vs Modal input)

---

## 🔄 SO SÁNH CÁC PHƯƠNG ÁN KHÁC

| Tiêu chí | Sider Menu (Đề xuất) | SubHeader Button | Floating Button | Context Menu |
|----------|----------------------|------------------|-----------------|--------------|
| **Tận dụng UI có sẵn** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐⭐⭐ |
| **Nhất quán pattern** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Dễ implement** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Không sửa nhiều file** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **UX quen thuộc** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Mobile friendly** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |

**Kết luận:** Sider Menu là lựa chọn tốt nhất vì:
1. UI đã có sẵn - không cần tạo mới
2. Pattern giống upload - dễ maintain
3. Chỉ sửa 3 files - ít rủi ro
4. User đã quen với vị trí này

---

## 🔗 THAM KHẢO

- **Pattern upload hiện tại:** 
  - `src/hooks/useFileUpload.tsx` - Upload file pattern
  - `src/utils/menuUtils.ts` - Menu click handler
  - `src/templates/Sider.tsx` - Button "Thêm tài liệu"
  
- **Pattern delete hiện tại:** 
  - `src/utils/fileUtils.ts` → `handleDeleteFile` - Modal confirm pattern
  
- **Pattern refresh:** 
  - `src/pages/PersonalFolder.tsx` - React Query invalidateQueries
  - `src/hooks/useFileUpload.tsx` - queryClient.invalidateQueries
  
- **UI có sẵn:**
  - `src/config/menu.tsx` - itemsSider với "Tạo thư mục mới"
  
- **API docs:** 
  - `docs/api.md` - Folder create endpoint

---

**Ngày tạo:** 2026-04-14  
**Phiên bản:** 2.0 (Cập nhật sau khi phát hiện UI có sẵn)  
**Trạng thái:** Đề xuất - Chờ phê duyệt

---

## 📝 CHANGELOG

### v2.0 (2026-04-14) - Kiểm tra kỹ code thực tế
**Phát hiện chính xác:**
- ✅ UI "Thêm tài liệu" có sẵn trong `Sider.tsx`
- ✅ Menu item "Tạo thư mục mới" (key: `new-folder`) có sẵn trong `menu.tsx`
- ✅ `handleMenuClick` có sẵn nhưng **chưa xử lý** key `new-folder`
- ✅ "Tải thư mục lên" chỉ upload files, **KHÔNG** tạo folder structure
- ✅ `createFolderApi` đã khai báo nhưng **chưa implement** (body rỗng)

**Cập nhật kiến trúc:**
- Chỉ cần sửa 2 files: `menuUtils.ts`, `Sider.tsx`
- Tạo 1 file mới: `folderUtils.ts`
- Implement 1 function: `createFolderApi` trong `folder.ts`
- Tổng impact: **Rất thấp**

**Sửa lỗi từ v1.0:**
- ❌ v1.0 đề xuất đặt button trong SubHeader (không cần thiết)
- ✅ v2.0 tận dụng UI có sẵn trong Sider

### v1.0 (2026-04-14) - Phiên bản đầu tiên
- Đề xuất đặt button trong SubHeader (không tối ưu)
- Chưa phát hiện UI có sẵn trong Sider
