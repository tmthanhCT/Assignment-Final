# User Management Module - Implementation Guide

## Overview
Module qu?n lý ng??i dùng ?ã ???c hoàn thi?n v?i các tính n?ng: Thêm, S?a, Xoá ng??i dùng.

## Changes Made

### 1. **Create.razor** - T?o ng??i dùng m?i
? **Thay ??i:**
- Lo?i b? yêu c?u b?t bu?c cho: **Name**, **Email** (tr??ng này là optional)
- Ch? yêu c?u b?t bu?c: **Username**, **Password**, **Confirm Password**, **Roles**
- Thêm các tr??ng optional: **Phone Number**, **Date of Birth**, **Address**, **Student ID**
- Thêm placeholder text ?? h??ng d?n ng??i dùng

? **Cách s? d?ng:**
1. Truy c?p `/users/create`
2. ?i?n **Username** (b?t bu?c)
3. ?i?n **Password** (b?t bu?c)
4. Xác nh?n m?t kh?u
5. Ch?n ít nh?t m?t **Role** (Lecturer, Student, ho?c Admin)
6. Các tr??ng khác là optional - có th? b? tr?ng
7. Nh?n "Create User"

### 2. **Edit.razor** - Ch?nh s?a ng??i dùng
? **Thay ??i:**
- Lo?i b? yêu c?u b?t bu?c cho: **Name**, **Email**
- Ch? yêu c?u: **Roles** (ít nh?t m?t role)
- Username không th? thay ??i
- H? tr? ch?nh s?a: Phone, DOB, Address, Student ID

? **Cách s? d?ng:**
1. Truy c?p `/users` ? Click "Edit" trên ng??i dùng mu?n s?a
2. Ch?nh s?a thông tin (t?t c? tr??ng là optional ngo?i tr? Roles)
3. ??m b?o ch?n ít nh?t m?t Role
4. Nh?n "Update"

### 3. **Index.razor** - Danh sách ng??i dùng
? **Thay ??i:**
- Hi?n th? riêng 2 c?t: **Lecturer** và **Student**
- Dùng badge màu ?? d? nh?n bi?t:
  - Lecturer: Badge xanh (bg-info)
  - Student: Badge xanh lá cây (bg-success)
  - "-" n?u không có role
- Thêm Actions: Edit, Delete cho m?i ng??i dùng

? **Cách s? d?ng:**
1. Truy c?p `/users`
2. Xem danh sách t?t c? ng??i dùng
3. Ki?m tra role Lecturer/Student trong c?t riêng
4. Click "Edit" ?? s?a ho?c "Delete" ?? xoá

### 4. **Delete.razor** - Xoá ng??i dùng
? **Tính n?ng:**
- Hi?n th? xác nh?n tr??c khi xoá
- C?nh báo: "This action cannot be undone"
- Hi?n th? thông tin ng??i dùng tr??c khi xoá

? **Cách s? d?ng:**
1. Truy c?p danh sách `/users`
2. Click "Delete" trên ng??i dùng mu?n xoá
3. Ki?m tra thông tin ng??i dùng
4. Click "Delete User" ?? xác nh?n

## Navbar Integration

### V? trí Menu
- **Location:** `Components/Layout/NavMenu.razor`
- **Name:** "User Management"
- **Icon:** ?? (bi-people-fill)
- **Route:** `/users`
- **Quy?n:** Admin only

```
?? User Management (ch? hi?n th? cho Admin)
```

### Cách Truy C?p
1. ??ng nh?p v?i tài kho?n Admin
2. Click "User Management" trên thanh menu bên trái
3. Ho?c truy c?p tr?c ti?p: `http://localhost:xxxx/users`

## Field Requirements Summary

| Tr??ng | Create | Edit | B?t Bu?c? |
|--------|--------|------|----------|
| Username | ? | Xem ch? | ? |
| Password | ? | ? | ? (Create only) |
| Name | ? | ? | ? |
| Email | ? | ? | ? |
| Roles | ? | ? | ? |
| Phone | ? | ? | ? |
| DOB | ? | ? | ? |
| Address | ? | ? | ? |
| Student ID | ? | ? | ? |

## Backend Service (UserService.cs)

### Available Methods
```csharp
// L?y t?t c? ng??i dùng v?i roles
GetAllUsersWithRolesAsync()

// L?y m?t ng??i dùng theo ID
GetUserByIdAsync(userId)

// L?y roles c?a m?t ng??i dùng
GetUserRolesAsync(user)

// T?o ng??i dùng m?i
CreateUserAsync(user, password, roles)

// C?p nh?t thông tin ng??i dùng
UpdateUserAsync(user)

// C?p nh?t roles c?a ng??i dùng
UpdateUserRolesAsync(user, newRoles)

// Xoá ng??i dùng
DeleteUserAsync(user)
```

## Notes
- ? T?t c? validate phía client (Blazor)
- ? H? tr? 3 roles: Lecturer, Student, Admin
- ? Username không th? thay ??i sau khi t?o
- ? M?t kh?u ch? ???c ??t khi t?o ng??i dùng m?i
- ? Danh sách ng??i dùng hi?n th? c?p (User, Roles)
- ? Navbar t? ??ng ?n/hi?n "User Management" d?a trên quy?n Admin

## Testing Checklist
- [ ] T?o ng??i dùng m?i (ch? ?i?n Username, Password, Role)
- [ ] T?o ng??i dùng v?i thêm thông tin optional
- [ ] Edit ng??i dùng - ch?nh s?a thông tin
- [ ] Edit ng??i dùng - thay ??i Role
- [ ] Xoá ng??i dùng - ki?m tra xác nh?n
- [ ] Ki?m tra navbar "User Management" ch? hi?n th? v?i Admin
- [ ] Ki?m tra validation - không ???c b? tr?ng Username/Password/Role
- [ ] Ki?m tra xác nh?n m?t kh?u ph?i trùng nhau
