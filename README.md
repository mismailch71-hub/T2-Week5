# T2-Week5
// external CSS ditunjukkan dengan kode berikut
<link rel="stylesheet" href="style2.css">
// Kode ini berfungsi untuk menghubungkan file HTML dengan file CSS terpisah sehingga pengaturan tampilan tidak ditulis langsung di HTML.

// box model dan flexbox dapat dilihat pada bagian CSS berikut:
.content {
    display: flex;
    justify-content: space-around;
    padding: 40px;
}
.card {
    background: transparent;
    padding: 20px;
    width: 30%;
    text-align: center;
    border: 2px  red;
    margin: 10px;
    color: red;
}
// Kode tersebut menunjukkan penggunaan flexbox melalui display: flex untuk mengatur tata letak elemen agar sejajar, serta penggunaan box model berupa margin, padding, dan border untuk mengatur jarak dan batas elemen.

penerapan hover effect dan responsive design dapat dilihat pada kode berikut:
.card:hover {
    background: black;
    color: lime;
    transform: scale(1.05);
    transition: 0.3s;
}
@media (max-width: 768px) {
    .content {
        flex-direction: column;
        align-items: center;
    }
}
kode :hover digunakan untuk memberikan efek interaktif saat kursor diarahkan ke elemen, sehingga tampilan menjadi lebih menarik. Sementara itu, media query digunakan untuk membuat tampilan menjadi responsif dengan mengubah layout menjadi vertikal saat layar lebih kecil, sehingga website tetap nyaman digunakan di berbagai perangkat.