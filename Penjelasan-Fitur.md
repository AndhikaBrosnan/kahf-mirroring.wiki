Fitur pada aplikasi ini antara lain: 

1. Login

Halaman login digunakan untuk mengidentifikasi pengguna yang sedang menggunakan aplikasi. Anda dapat login dengan menggunakan url https://kahf-mirroring.vercel.app/login. Jika anda melakukan login, anda dapat melihat email anda pada navbar jika anda sudah melakukan login. 

2. Product

Anda dapat melihat list product pada url https://kahf-mirroring.vercel.app/. Pada halaman product, anda dapat melihat list product yang diambil dari api yang telah disediakan (https://paragon-training-api.herokuapp.com/products). Halaman produk menampilkan gambar dan nama produk. Keranjang belanja/ cart dapat ditambah pada dengan melakukan klik tombol ‘ADD TO CART’. Setelah ditambah, maka tombol akan berganti menjadi ‘VIEW CART’ untuk melihat daftar cart. 

Product terdiri dari component ProductList dan Product dimana component Product di iterasi di dalam ProductList sesuai data yang ada. Library yang digunakan adalah useDispatch dan useSelector sebagai hooks redux pada component ProductList. useDispatch digunakan untuk melakukan dispatch response pada action yang nantinya akan ‘triggering’ reducer untuk dapat update redux state. Sementara useSelector digunakan untuk memanggil data yang terdapat pada redux state. Dikarenakan pada ProductList saya membutuhkan state products, maka saya memanggil state products menggunakan useSelector. 

4. Cart

Page Cart atau keranjang belanja adalah page yang menampilkan produk yang anda pilih di halaman produk. Pada halaman cart anda dapat melihat gambar dan nama produk yang anda pilih. Anda dapat melihat list cart pada url https://kahf-mirroring.vercel.app/cart. 

Halaman Cart terdiri dari component CartList dan component Cart. Component Cart di iterasi pada component CartList sesuai data yang diinputkan user. Component CartList juga menggunakan hooks useDispatch dan useSelector. useDispatch digunakan untuk melakukan dispatch ke reducer pada action, dan useSelector digunakan untuk memanggil state pada reducer yang akan nantinya akan ditampilkan pada component Cart.

5. Navigation Bar

Navigation bar (Navbar) adalah component yang harus ada pada setiap page dan akan selalu muncul. Oleh karena itu, component ini diletakan pada Component Route. Pada component Navbar saya menggunakan useSelector untuk memanggil data jumlah cart dan akun yang sedang login. 

6. Component lain pada Menu di Navigation Bar

Menu Home, Brand, Kahf Program, dan Discovery akan mengarah ke masing masing component. Masing-masing component memberikan informasi bahwa pengguna sedang berada pada page menu yang dipilih.
