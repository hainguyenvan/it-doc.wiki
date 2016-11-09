#### 1. Cấu trúc của một file MP3
+ Một file MP3 thì được bắt đầu từ **A->M**
+ Chi tiết một file MP3
  + A(Length 11 bits,Position 31-21) Bit cấu hình
  + B(Length 2 bits,Position 20-19) Bit định dạng phiên bản file MP3
    + 00-Version 2.5
    + 01-Version reserved
    + 10-Version 2
    + 11-Version 1
    **Note**: Version 2.5 thì không hỗ trợ bộ giả mã mở rộng và nó khuyến khích dùng 12 bits 
    cho trường A thay vì dùng 11 bits  
  + C(Length 2 bits,Position 18-17) Bit mô tả layer
    + 00-reserved
    + 01-Layer III
    + 10-Layer II
    + 11-Layer I
  + D(Length 1 bits,Position 16) Bit bảo vệ 
    
#### 2. Tham khảo
+ http://mpgedit.org/mpgedit/mpeg_format/MP3Format.html