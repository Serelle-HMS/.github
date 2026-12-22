<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Serelle-HMS/.github/main/profile/assets/banner-dark.png">
  <img alt="SERELLE – Hệ thống đặt lịch khám, hồ sơ bệnh án điện tử và vận hành phòng khám" src="https://raw.githubusercontent.com/Serelle-HMS/.github/main/profile/assets/banner-light.png" width="100%">
</picture>

<br />

[Wiki dự án](https://github.com/Serelle-HMS/info/wiki) · [Mã nguồn](https://github.com/Serelle-HMS/web) · [Thiết kế Figma](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype) · [Danh sách chức năng](https://github.com/Serelle-HMS/info/wiki/Danh-sach-chuc-nang) · [Quy trình Scrum](https://github.com/Serelle-HMS/info/wiki/Quy-trinh-Scrum)

</div>

## Giới thiệu

**SERELLE** là ứng dụng web đặt lịch khám, quản lý hồ sơ sức khỏe điện tử và vận hành phòng khám ngoại trú, thực hiện trong môn **SE347 – Công nghệ web và ứng dụng** (Trường Đại học Công nghệ Thông tin – ĐHQG-HCM). Hệ thống phục vụ 3 vai trò: **Bệnh nhân**, **Bác sĩ** và **Quản trị viên**. Luồng chức năng dành cho bệnh nhân tham khảo ứng dụng UMC Care của Bệnh viện Đại học Y Dược TP.HCM.

> [!NOTE]
> Chuyên khoa, bác sĩ, khung giờ, giá khám, hồ sơ và bài viết sức khỏe là dữ liệu mẫu phục vụ mục đích học tập. Thanh toán được mô phỏng, không kết nối cổng thanh toán thật.

## Giao diện tiêu biểu

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Serelle-HMS/.github/main/profile/assets/preview-patient-home.png" alt="Trang chủ SERELLE – Cổng Bệnh nhân" width="100%" /><br />
      <sub><b>Trang chủ · Cổng Bệnh nhân</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Serelle-HMS/.github/main/profile/assets/preview-doctor-portal.png" alt="Lịch hẹn hôm nay – Cổng Bác sĩ" width="100%" /><br />
      <sub><b>Lịch hẹn hôm nay · Cổng Bác sĩ</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Serelle-HMS/.github/main/profile/assets/preview-admin-dashboard.png" alt="Tổng quan – Cổng Quản trị" width="100%" /><br />
      <sub><b>Tổng quan · Cổng Quản trị</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Xem đầy đủ các luồng thiết kế tương tác tại <a href="https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype">Serelle UX/UI prototype (Figma)</a>.</sub>
</p>

## Phạm vi 3 cổng

| Cổng | Chức năng chính |
|---|---|
| **Bệnh nhân** | Đặt lịch khám theo 4 khung giờ (tối đa 15 lượt/khung), thanh toán mô phỏng, nhận phiếu khám điện tử có mã QR, tự khai tiền sử bệnh, xem kết quả khám có cấu trúc, đơn thuốc, lịch tái khám và lọc lịch sử khám. |
| **Bác sĩ** | Xem lịch làm việc và hàng chờ theo ca, tiếp nhận lượt khám, lập hồ sơ khám có cấu trúc (lý do khám, triệu chứng, dấu hiệu sinh tồn, chẩn đoán, hướng điều trị, đơn thuốc, cận lâm sàng), lưu vết hiệu chỉnh kèm lý do và tra cứu hồ sơ bệnh nhân. |
| **Quản trị viên** | Bảng điều khiển Tổng quan 8 chỉ số vận hành, quản lý tài khoản bác sĩ & bệnh nhân (tạo tài khoản, khóa/mở khóa), quản lý chuyên khoa & giá khám, bật/tắt nhận khám của bác sĩ, theo dõi lịch đặt khám, thanh toán và nhật ký hoạt động. |

> **Thông tin đồ án:** Môn SE347 – Công nghệ web và ứng dụng (UIT) · Nhóm 5 thành viên · Quy trình Scrum · Hạn hoàn thành: **28/12/2026**

## Công nghệ

![TypeScript](https://img.shields.io/badge/TypeScript-1E293B?style=for-the-badge&logo=typescript&logoColor=F8F8F6)
![React](https://img.shields.io/badge/React-1E293B?style=for-the-badge&logo=react&logoColor=F8F8F6)
![Vite](https://img.shields.io/badge/Vite-1E293B?style=for-the-badge&logo=vite&logoColor=F8F8F6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1E293B?style=for-the-badge&logo=tailwindcss&logoColor=F8F8F6)
![Rive](https://img.shields.io/badge/Rive-1E293B?style=for-the-badge&logo=rive&logoColor=F8F8F6)
![Node.js](https://img.shields.io/badge/Node.js-1E293B?style=for-the-badge&logo=nodedotjs&logoColor=F8F8F6)
![Express](https://img.shields.io/badge/Express-1E293B?style=for-the-badge&logo=express&logoColor=F8F8F6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E293B?style=for-the-badge&logo=postgresql&logoColor=F8F8F6)
![Prisma](https://img.shields.io/badge/Prisma-1E293B?style=for-the-badge&logo=prisma&logoColor=F8F8F6)
![Vitest](https://img.shields.io/badge/Vitest-1E293B?style=for-the-badge&logo=vitest&logoColor=F8F8F6)

## Repository

| Repository | Mô tả |
|---|---|
| [Serelle-HMS/web](https://github.com/Serelle-HMS/web) | Mã nguồn ứng dụng (monorepo gồm giao diện React và máy chủ Node.js/Express + Prisma) |
| [Serelle-HMS/info](https://github.com/Serelle-HMS/info) | Wiki tài liệu phân tích, thiết kế, API và quy trình Scrum của nhóm |
| [Serelle-HMS/.github](https://github.com/Serelle-HMS/.github) | Trang giới thiệu và bộ tài nguyên hiển thị của tổ chức |

## Tài liệu (Wiki)

Toàn bộ tài liệu dự án được duy trì tại [Wiki dự án](https://github.com/Serelle-HMS/info/wiki).

| Trang | Nội dung |
|---|---|
| [Mục tiêu và phạm vi](https://github.com/Serelle-HMS/info/wiki/Muc-tieu-va-pham-vi) | Bối cảnh, đối tượng sử dụng, phạm vi, ràng buộc và giả định |
| [Danh sách chức năng](https://github.com/Serelle-HMS/info/wiki/Danh-sach-chuc-nang) | Đặc tả chi tiết các chức năng theo từng vai trò |
| [Thiết kế giao diện](https://github.com/Serelle-HMS/info/wiki/Thiet-ke-giao-dien) | Hệ thống thiết kế Giấy & Mực, bảng màu và liên kết Figma từng màn hình |
| [Danh sách API](https://github.com/Serelle-HMS/info/wiki/Danh-sach-API) | Danh mục endpoint REST API của hệ thống |
| [Quy ước API](https://github.com/Serelle-HMS/info/wiki/Quy-uoc-API) | Quy ước phản hồi, phân trang, mã lỗi và kiểm tra quyền |
| [Kiến trúc và cấu trúc repo](https://github.com/Serelle-HMS/info/wiki/Kien-truc-va-cau-truc-repo) | Công nghệ, kiến trúc tổng quan và tổ chức thư mục |
| [Thành viên và vai trò](https://github.com/Serelle-HMS/info/wiki/Thanh-vien-va-vai-tro) | Nhóm 5 thành viên và phân công công việc |
| [Quy trình Scrum](https://github.com/Serelle-HMS/info/wiki/Quy-trinh-Scrum) | Lịch sprint, các sự kiện và cách quản lý trên Jira |
| [Quy ước Git](https://github.com/Serelle-HMS/info/wiki/Quy-uoc-Git) | Quy ước nhánh, commit và pull request |
| [Hướng dẫn chạy dự án](https://github.com/Serelle-HMS/info/wiki/Huong-dan-chay-du-an) | Cài đặt môi trường, cơ sở dữ liệu và chạy cục bộ |
