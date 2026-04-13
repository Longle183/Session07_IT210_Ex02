Việc lặp lại đoạn code model.addAttribute(\"categories\", \...) ở cả 3 hàm GET đang vi phạm nguyên tắc lập trình nổi tiếng nào? Nếu sau này nhà hàng mở rộng ra 20 trang giao diện đều cần danh sách \"Nhóm món ăn\" này, rủi ro về mặt bảo trì code là gì?

Phần 1: phân tích ex2

Trong DishController, việc lặp lại đoạn model.addAttribute(\"categories\", \...) ở cả 3 hàm GET là vi phạm nguyên tắc DRY (Don\'t Repeat Yourself). Nếu sau này có tới 20 trang đều cần danh sách này, mỗi lần thêm/sửa nhóm món ăn bạn phải chỉnh sửa ở rất nhiều chỗ -\> dễ quên, dễ sai, gây khó bảo trì và làm Controller phình to.
