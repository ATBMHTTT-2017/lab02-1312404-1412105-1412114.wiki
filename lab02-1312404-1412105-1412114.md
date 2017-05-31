# AN TOÀN BẢO MẬT HỆ THỐNG THÔNG TIN
### BÁO CÁO LAB02: CÁC CƠ CHẾ MÃ HÓA
#### I. Giới thiệu nhóm
* Thái Quỳnh Nhi - 1412105
* Ngô Tiến Dũng - 1412105
* Huỳnh Quang Dự - 1412114
#### II. Nội dung
##### 1. Yêu cầu 1
###### * Đặt vấn đề:
Ở bài tập lab01 (Sử dụng cơ chế Virtual private database) đã giải quyết hầu như tất cả các vấn đề bảo mật xung quanh thuộc tính lương của mỗi user. Bài tập Lab02 chủ yếu đối tượng bảo mật hướng tới là user ‘DBA’.
###### * Giải quyết:
* Để thiết lập mã hoá trên thuộc tính lương nhóm tiến hành xây dựng các function, store procedure, các view và các policy để giúp thự hiện các công việc insert, update, select.

* Trên các store procedure dùng để insert và update nhóm thực hiện cùng 1 cơ chế mã hoá để mã hoá trên thuộc tính lương. Đây là phương pháp mã hoá song song. Một hướng giải quyết không mong muốn của nhóm. Nhóm thiết lập các quyền trên store procedure dành riêng cho ‘DBA’, và nhóm quyết định dùng mã của nhân viên + ‘1412105’  ( thay thế public key của nhân viên đối với user ‘DBA’) làm quy tắc tạo khoá mã hoá trên tất cả các hàm mã hoá lương của nhân viẻn. Đây là cách giải quyết chấp vá cho sự thật là nhóm không thể xây dựng hay sử dụng các phần mềm tạo khoá bất đối xứng trên oracle.

       PUBLIC_KEY := UTL_RAW.CAST_TO_RAW(CONVERT(P_EMPLOYEEID || '1412105', 'AL32UTF8', 'WE8MSWIN1252'));
       P_SALARY_INPUT := UTL_RAW.CAST_FROM_NUMBER(P_SALARY);
       ENCRYPT_DATA := DBMS_CRYPTO.ENCRYPT(P_SALARY_INPUT, 4353, PUBLIC_KEY);

* Trên đối tượng view xây dựng lại cơ chế giải mã phù hợp với cơ chế mã hoá đã thiết lập với các store procedure insert và update ở trên ( sử dụng sys_context để lấy mã user, mô phỏng đây là private key dùng để giải mã của mỗi nhân viên). Sau đó nhóm xây dựng các policy tương tự như yêu cầu Lab01 vào đối tượng view.

       CREATE OR REPLACE
       VIEW ATBMHTTT_LAB02.Employee_View_1412105
       AS
       ...
       UTL_RAW.CAST_TO_NUMBER(SYS.DBMS_CRYPTO.DECRYPT(Salary, 4353, UTL_RAW.CAST_TO_RAW(CONVERT(EMPLOYEEID ||'1412105', 'AL32UTF8', 'WE8MSWIN1252')))) as Salary
       FROM ATBMHTTT_LAB02.Employee_1412105;
##### * Nhận xét: 
Các quá trình insert, update đều thực hiện thông qua các store procedure, và select dựa trên view. Điều đó giúp bảo mật hầu như tuyệt đối trên thuộc tính lương. Cho dù đối với DBA. Nếu họ muôn select lương thì cũng chỉ là lương đã được mã hoá.


