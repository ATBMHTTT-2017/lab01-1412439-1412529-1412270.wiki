# Nội dung # 
Trưởng dự án chỉ được phép đọc, ghi thông tin cho dự án của mình
Thực hiện: tạo một hàm để lấy mã các dự án mà trưởng phòng đó tham gia (dựa vào tên đăng nhập của trưởng phòng). Dùng hàm đó để đăng kí Policy cho đối tượng.
 ## Cài đặt hàm ##
  * Đầu tiên khai báo các biến cho hàm: biến userid(tên đăng nhập đồng thời là mã nhân viên) lấy thông tin thông qua hàm SYS_CONTEXT('USERENV', 'SESSION_USER'), biến mp lưu mã phòng và biến temp lưu giữ liệu tạm(kết quả tìm kiếm trong các bảng).
  * Tiếp ta xét nhân viên đang truy cập hệ thống có đang làm trưởng phòng ban, chi nhánh, hay trưởng dự án nào không. Thực * hiện bằng cách tìm xem mã nhân viên đăng nhập có tồn tại trong các bảng DEAN, PHONGBAN, CHINHANH không.
  Nếu không ta tìm kiếm mã phòng tương ứng với nhân viên đó, rồi lưu mã phòng vào biến mp. mp cũng là kết quả trả về của hàm 
   --create function view data from duan
  CREATE OR REPLACE FUNCTION TTDUAN(
  p_schema varchar2,
  p_obj varchar2)
  return VARCHAR2
  as
    USERID char(5);
    DA VARCHAR2(20);
  begin 
    USERID := SYS_CONTEXT('USERENV', 'SESSION_USER');
    SELECT MADA INTO DA FROM DUAN WHERE TRUONGDA = 'NV005';
    RETURN 'DUAN = ' || 'DA003';
    EXCEPTION
      WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE ('No Data Found');
  end;

## Đăng ký Policy cho đối tượng (sử dụng thủ tục add_policy trong package DBMS_RLS)
 Đăng kí với schema chứa data(system), đối tượng cho chính sách bảo mật là bảng CHITIEU, hành động SELECT, INSERT, UPDATE, hàm vừa tạo TTDUAN và cuối cùng đặt tên cho Policy.  

  --add policy07
  BEGIN DBMS_RLS.add_policy
    (object_schema => 'system',
    object_name => 'CHITIEU',
    function_schema => 'system',
    statement_types => 'SELECT, INSERT, UPDATE',
    policy_function => 'TTDUAN',
    policy_name => 'P_DUAN');
  END;


## Gỡ bỏ Policy cho đối tượng(sử dụng thủ tục drop_policy trong `package DBMS_RLS)
  --drop policy07
  BEGIN 
    DBMS_RLS.DROP_POLICY
    (OBJECT_NAME  => 'CHITIEU',
    POLICY_NAME => 'P_DUAN',
    OBJECT_SCHEMA => 'SYSTEM');
  END;