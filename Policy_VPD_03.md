# Nội dung: Tất cả nhân viên bình thường(trừ các trưởng phòng ban, trưởng dự án và các trưởng chi nhánh) được phép xem thông tin của các nhân viên cùng phòng ban nhưng không bao gồm lương(chỉ được xem lương của bản thân).
Thực hiện: ta chia yêu cầu đề bài làm 2 phần để cài đặt 2 Policy tương ứng.
1 Policy cho việc xem thông tin các nhân viên cùng phòng ban và 1 Policy để hạn chế xem lương các nhân viên khác.
 (Nhóm chỉ cài đặt Policy đầu)
-Policy thứ nhất:
 ## Cài đặt hàm:
  * Đầu tiên khai báo các biến cho hàm: biến userid(tên đăng nhập đồng thời là mã nhân viên) lấy thông tin thông qua hàm SYS_CONTEXT('USERENV', 'SESSION_USER'), biến mp lưu mã phòng và biến temp lưu giữ liệu tạm(kết quả tìm kiếm trong các bảng).
  * Tiếp ta xét nhân viên đang truy cập hệ thống có đang làm trưởng phòng ban, chi nhánh, hay trưởng dự án nào không. Thực * hiện bằng cách tìm xem mã nhân viên đăng nhập có tồn tại trong các bảng DEAN, PHONGBAN, CHINHANH không.
  Nếu không ta tìm kiếm mã phòng tương ứng với nhân viên đó, rồi lưu mã phòng vào biến mp. mp cũng là kết quả trả về của hàm 
> --create function view data from NHANVIEN
>  CREATE OR REPLACE FUNCTION VIEWINFONHANVIEN(
>   p_Schema varchar2,
>   p_obj varchar2)
>   return varchar2
>   is
>     userid char(5);
>     mp char(5);
>     temp int;
>   begin 
>     userid := SYS_CONTEXT('USERENV', 'SESSION_USER');
>     select count(*) into temp from PHONGBAN where truongphong = userid;
>     if(temp > 0)
>       then return '';
>       end if;
>     select count(*) into temp from DUAN where truongda = userid;
>     if(temp > 0)
>       then return '';
>       end if;
>     select count(*) into temp from CHINHANH where truongchinhanh = userid;
>     if(temp > 0)
>       then return '';
>       end if; 
>     select maPhong into mp from NHANVIEN where maNV = userid;
>     return mp;
>   end ;

## Đăng ký Policy cho đối tượng (sử dụng thủ tục add_policy trong package DBMS_RLS)
 Đăng kí với schema chứa data(system), đối tượng cho chính sách bảo mật là bảng NHANVIEN, hành động SELECT, hàm vừa tạo VIEWINFONHANVIEN và cuối cùng đặt tên cho Policy.  
` --Add policy`
  `BEGIN DBMS_RLS.add_policy`
    `(object_schema => 'system',`
    `object_name => 'NHANVIEN',`
    `function_schema => 'system',`
    `statement_types => 'SELECT',`
    `policy_function => 'VIEWINFONHANVIEN',`
    `policy_name => 'P_INFONHANVIEN')`
  `END;`

## Gỡ bỏ Policy cho đối tượng(sử dụng thủ tục drop_policy trong `package DBMS_RLS)
`--crop policy`
  `BEGIN DBMS_RLS.add_policy`
    `(object_schema => 'system',`
    `object_name => 'NHANVIEN',`
    `policy_name =>` 'VIEWINFONHANVIEN')`
  `END;`
