# Reflection

## 1. What are the key differences between unary, server streaming, and bidirectional streaming RPC methods, and when is each most suitable?

Unary RPC menggunakan satu request dan satu response, cocok untuk operasi sederhana seperti pembayaran. Server streaming menggunakan satu request dan banyak response, cocok untuk data bertahap seperti riwayat transaksi. Bidirectional streaming memungkinkan client dan server saling mengirim banyak pesan, cocok untuk komunikasi real-time seperti chat.

## 2. What are the potential security considerations involved in implementing a gRPC service in Rust, particularly around authentication, authorization, and data encryption?

Keamanan gRPC perlu mencakup authentication untuk memastikan identitas client, authorization untuk membatasi akses sesuai hak user, dan encryption seperti TLS untuk melindungi data. Selain itu, input juga harus divalidasi agar service tidak mudah disalahgunakan.

## 3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?

Tantangannya adalah menjaga koneksi tetap stabil, menangani client yang lambat, mengatur urutan pesan, dan mencegah queue pesan menumpuk. Error handling juga penting agar satu pesan gagal tidak langsung merusak seluruh stream.

## 4. What are the advantages and disadvantages of using ReceiverStream for streaming responses in Rust gRPC services?

ReceiverStream memudahkan pengubahan Tokio channel menjadi stream response untuk tonic. Kekurangannya, developer tetap harus mengatur buffer, channel close, dan backpressure agar tidak terjadi penumpukan pesan.

## 5. In what ways could the Rust gRPC code be structured to promote code reuse and modularity across services?

Kode dapat dipisahkan berdasarkan service, misalnya payment_service.rs, transaction_service.rs, dan chat_service.rs. Business logic juga sebaiknya dipisahkan dari handler gRPC agar kode lebih mudah diuji dan dikembangkan.

## 6. How could the MyPaymentService implementation be extended to support more complex payment processing logic?

MyPaymentService dapat dikembangkan dengan validasi request, pengecekan saldo, penyimpanan transaksi, integrasi payment gateway, idempotency, dan error handling. Ini penting agar pembayaran tidak diproses ganda dan lebih aman.

## 7. What is the impact of adopting gRPC as the communication protocol on the overall architecture and design of distributed systems?

gRPC membuat komunikasi antarservice lebih terstruktur karena menggunakan kontrak dari Protocol Buffers. Ini cocok untuk distributed system, terutama komunikasi internal, tetapi perubahan pada file `.proto` harus dikelola dengan hati-hati.

## 8. What are the advantages and disadvantages of HTTP/2 compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?

HTTP/2 mendukung multiplexing, header compression, dan streaming yang efisien. Ini lebih cocok untuk gRPC dibanding HTTP/1.1 biasa. Namun, debugging HTTP/2/gRPC biasanya lebih sulit dibanding REST JSON biasa.

## 9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?

REST umumnya memakai pola satu request dan satu response, sehingga sederhana tetapi kurang ideal untuk real-time. gRPC bidirectional streaming lebih responsif karena client dan server dapat terus bertukar pesan dalam satu koneksi.

## 10. What are the implications of using Protocol Buffers as the serialization format in gRPC, compared to JSON in REST APIs?

Protocol Buffers lebih strict karena memakai schema, lebih efisien, dan mendukung type safety. JSON lebih mudah dibaca manusia dan lebih mudah diuji secara manual, tetapi kurang ketat dibanding Protocol Buffers.