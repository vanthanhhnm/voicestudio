# Mô hình cho VoiceStudio for Blind

Ứng dụng tự tải các tệp này khi người dùng chọn cài. Không cần tải tay.

## melband-roformer-vocal-401
Tách giọng và nhạc.
- Mô hình gốc: Mel-Band RoFormer Vocal của Kimberley Jensen, https://huggingface.co/KimberleyJSN/melbandroformer, giấy phép MIT.
- Thay đổi: chuyển từ PyTorch sang ONNX, độ dài cố định 401 khung, trọng số 16 bit, chia thành nhiều tệp dưới 100 MB.
