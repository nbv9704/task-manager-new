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

1. ✅ `folderApi.createFolderApi()` đã được khai báo (nhưng chưa implement)
2. ✅ `FileCard` component đã xử lý cả file và folder
3. ✅ `BreadcrumbContext` quản lý navigation giữa các folder
4. ✅ `PersonalFolder` page dùng `useQuery` với `refetch` để refresh data
5. ✅ Pattern delete đã hoàn thiện với Modal confirm + refresh

---

## 💡 ĐỀ XUẤT KIẾN TRÚC TỐI ƯU

### 1. Vị trí đặt nút "Tạo folder"

**✅ Khuyến nghị: Đặt trong `SubHeader.tsx`**

**Lý do:**
- ✅ Nằm cùng breadcrumb - ngữ cảnh rõ ràng
- ✅ Gần search bar - UI hợp lý
- ✅ Không làm rối FileCard component
- ✅ Dễ truy cập từ mọi vị trí trong folder

**Vị trí thay thế: Floating button trong `FileCard`**
- ⚠️ Có thể gây rối UI
- ⚠️ Khó responsive
- ⚠️ Không phù hợp với design hiện tại

### 2. Luồng xử lý

```
SubHeader (nút Tạo folder)
    ↓
Modal/Drawer nhập thông tin
    ↓
folderApi.createFolderApi()
    ↓
onRefresh() callback
    ↓
PersonalFolder refetch data
    ↓
FileCard hiển thị folder mới
```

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
import { createElement, useState } from 'react'
import { FolderAddOutlined } from '@ant-design/icons'
import { folderApi } from '~/api/folder'

export const handleCreateFolder = (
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
      onChange: (e) => {
        folderName = e.target.value
      },
      onPressEnter: () => {
        Modal.destroyAll()
        // Trigger submit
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

**SubHeader.tsx:**
```typescript
import { Button } from 'antd'
import { FolderAddOutlined } from '@ant-design/icons'
import { handleCreateFolder } from '~/utils/folderUtils'
import { useBreadcrumb } from '~/context/BreadcrumbContext'

function SubHeader({ onRefresh }: { onRefresh?: () => void }) {
  const { pathStack } = useBreadcrumb()
  const currentFolderId = pathStack[pathStack.length - 1]?.id

  return (
    <Flex align='center' justify='space-between'>
      <Breadcrumb ... />
      <Flex gap={16}>
        <Button
          type='primary'
          icon={<FolderAddOutlined />}
          onClick={() => handleCreateFolder(currentFolderId, onRefresh)}
        >
          Tạo thư mục
        </Button>
        <Input ... />
        {/* View toggle */}
      </Flex>
    </Flex>
  )
}
```

**PersonalFolder.tsx:**
```typescript
function PersonalFolder() {
  const { view } = useView()
  const { data: items = [], isLoading, refetch } = useQuery({...})

  return (
    <>
      <SubHeader onRefresh={refetch} />
      <FileCard 
        vertical={view === 'grid'} 
        items={items} 
        isLoading={isLoading} 
        onRefresh={refetch} 
      />
    </>
  )
}
```

---

## 🎯 ƯU ĐIỂM KIẾN TRÚC NÀY

### 1. Tái sử dụng pattern hiện có
- Giống logic delete: Modal confirm → API call → refresh
- Dùng lại `onRefresh` callback pattern
- Nhất quán với codebase hiện tại

### 2. Separation of concerns
- **SubHeader:** UI trigger
- **Utils:** Business logic
- **API:** Data layer
- **PersonalFolder:** Data management

### 3. Không làm phức tạp FileCard
- FileCard chỉ hiển thị, không quản lý CRUD
- Giữ nguyên responsibility hiện tại
- Single Responsibility Principle

### 4. Dễ mở rộng
- Thêm validation dễ dàng
- Thêm color picker cho folder
- Hỗ trợ nested folder (dùng `parentId` từ breadcrumb)
- Có thể thêm description, icon, v.v.

### 5. Sync hoàn hảo
- Dùng React Query refetch - tự động sync
- Không cần manual state management
- Cache invalidation tự động
- Optimistic updates có thể thêm sau

---

## 📦 CÁC FILE CẦN TẠO/SỬA

### Tạo mới
- ✨ `src/utils/folderUtils.ts` - Logic create folder

### Sửa
- 🔧 `src/api/folder.ts` - Implement createFolderApi
- 🔧 `src/templates/SubHeader.tsx` - Thêm button + nhận onRefresh
- 🔧 `src/pages/PersonalFolder.tsx` - Truyền refetch xuống SubHeader

### Không sửa
- ✅ `src/components/FileCard.tsx`
- ✅ `src/components/FileGridCard.tsx`
- ✅ `src/context/BreadcrumbContext.tsx`
- ✅ `src/config/fileMenuItems.tsx`

---

## ⚠️ LƯU Ý QUAN TRỌNG

### 1. ParentId
- Nếu đang ở root: `parentId = null` hoặc `""`
- Nếu đang ở trong folder con: lấy từ `pathStack[pathStack.length - 1]?.id`
- API cần xử lý cả 2 trường hợp

### 2. OwnerId
- Hiện tại hardcode `"1"`
- **TODO:** Lấy từ auth context khi có authentication
- Cần refactor sau khi có user management

### 3. Color picker
- Phase 1: Dùng default color `#ffffff`
- Phase 2: Thêm color picker trong Modal
- Có thể dùng Ant Design ColorPicker component

### 4. Validation
- ✅ Tên folder không được rỗng
- ✅ Giới hạn độ dài (maxLength: 100)
- 🔜 Kiểm tra tên folder trùng
- 🔜 Kiểm tra ký tự đặc biệt không hợp lệ
- 🔜 Trim whitespace

### 5. Loading state
- Modal tự xử lý loading khi `onOk` return Promise
- Không cần thêm state riêng
- Có thể thêm loading indicator nếu cần

### 6. Error handling
- API error → hiển thị Modal.error
- Network error → retry logic
- Validation error → inline error message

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

## 📊 SO SÁNH VỚI CÁC PHƯƠNG ÁN KHÁC

| Tiêu chí | SubHeader (Đề xuất) | Floating Button | Context Menu | Sidebar |
|----------|---------------------|-----------------|--------------|---------|
| UX | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| Dễ implement | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| Consistency | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Mobile friendly | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| Discoverable | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |

**Kết luận:** SubHeader là lựa chọn tốt nhất với điểm số cao nhất về tổng thể.

---

## 🔗 THAM KHẢO

- Pattern delete hiện tại: `src/utils/fileUtils.ts` → `handleDeleteFile`
- Pattern refresh: `src/pages/PersonalFolder.tsx` → `refetch`
- Modal confirm: Ant Design Modal.confirm API
- API docs: `docs/api.md`

---

**Ngày tạo:** 2026-04-14  
**Phiên bản:** 1.0  
**Trạng thái:** Đề xuất - Chờ phê duyệt
