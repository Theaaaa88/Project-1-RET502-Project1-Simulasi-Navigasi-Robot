# Middle Semester Exam

Praktikum ini bertujuan untuk membuat simulasi robot menggunakan ROS 2, Gazebo, dan RViz sebelum diterapkan pada perangkat keras sebenarnya. Simulasi digunakan untuk menguji pergerakan robot, integrasi sensor, sistem kendali, dan komunikasi antarperangkat lunak. Dengan demikian, kesalahan pada desain maupun program dapat diketahui lebih awal sehingga proses implementasi hardware menjadi lebih mudah dan terarah.

Folder kerja yang dipakai di sini adalah:

- `src/obstacle_auto_capture/src/obstacle_sim/` : package ROS utama
- `src/obstacle_auto_capture/src/obstacle_sim/worlds/` : file world Gazebo
- `src/obstacle_auto_capture/src/obstacle_sim/urdf/` : deskripsi robot (URDF)
- `src/obstacle_auto_capture/src/obstacle_sim/launch/` : launcher ROS
- `src/obstacle_auto_capture/src/obstacle_sim/config/` : bridge topic ROS-Gazebo
- `src/obstacle_auto_capture/src/obstacle_sim/obstacle_sim/` : node ROS dan logika utama
- `src/obstacle_auto_capture/src/obstacle_sim/rviz/` : konfigurasi RViz

File / folder	Fungsinya
launch/sim.launch.py	Tombol "start": menjalankan semua sekaligus
obstacle_sim/avoider_core.py	Otak robot: deteksi warna dan tentukan arah
obstacle_sim/avoider_node.py	Penghubung otak robot dengan ROS 2
obstacle_sim/field_layout.py	Koordinat lapangan, bola, dan gerbang
worlds/	Lapangan versi kiri dan kanan
urdf/robot_kotak.urdf	Bentuk robot, roda, dan kamera
config/bridge.yaml	Jembatan data antara Gazebo dan ROS 2
rviz/sim.rviz	Tampilan RViz

Lintasan yang digunakan berbentuk area persegi panjang dengan beberapa jalur dan objek berwarna merah, hijau, serta balok biru dan hijau. Lintasan ini digunakan sebagai area pengujian pergerakan robot, pengambilan objek, dan pendeteksian rintangan.

<img width="345" height="309" alt="image" src="https://github.com/user-attachments/assets/786711e6-fbe4-4070-9034-b50078fc2f24" />

Gazebo digunakan untuk menampilkan lingkungan simulasi, termasuk lintasan, robot, dan objek yang ada di sekitarnya. Sementara itu, RViz digunakan untuk memantau pergerakan robot, visualisasi sensor, serta hasil pendeteksian objek selama simulasi berlangsung. 

<img width="476" height="267" alt="image" src="https://github.com/user-attachments/assets/ba5ff27b-0afe-47b4-8f60-cd35db45234d" />

Bola berwarna merah dan hijau digunakan sebagai objek penghalang (obstacle) pada lintasan. Robot mendeteksi keberadaan objek tersebut melalui sistem sensor atau kamera, kemudian menggunakan informasi tersebut sebagai acuan untuk menghindari rintangan saat bergerak.

<img width="473" height="266" alt="image" src="https://github.com/user-attachments/assets/014c0f13-4fa9-4272-9e77-549f3ddc85c5" />

Berdasarkan hasil simulasi, robot berhasil mendeteksi dan menampilkan balok biru melalui tampilan kamera di RViz. Hasil tangkapan tersebut menunjukkan bahwa sistem kamera dapat mengenali objek berwarna biru sebagai target. 
<img width="475" height="267" alt="image" src="https://github.com/user-attachments/assets/64a49c52-bfcd-41dd-8e39-d6ded3ff18b5" />

Robot juga berhasil mendeteksi balok hijau melalui kamera. Hasil tangkapan ditampilkan pada panel RViz sehingga proses pengenalan objek berwarna hijau dapat dipantau selama simulasi.

<img width="474" height="267" alt="image" src="https://github.com/user-attachments/assets/8ccff079-f2aa-4e0a-bad5-1ac6158d82b8" />

Pada tahap akhir, robot diarahkan menuju titik tujuan atau area finish yang telah ditentukan. Robot diharapkan berhenti setelah mencapai titik tersebut sebagai tanda bahwa proses navigasi dan simulasi telah selesai.

<img width="474" height="267" alt="image" src="https://github.com/user-attachments/assets/7219e798-99fc-4480-baa5-5bcd5c869915" />

 Video Demo Project https://drive.google.com/file/d/1QOmnj2tdeXpENKIcvgDpL35xbAwFSBEa/ view?usp=drive_link

Kesimpulan
Berdasarkan praktikum yang telah dilakukan, dapat disimpulkan bahwa ROS 2, Gazebo, dan RViz merupakan perangkat lunak yang dapat digunakan untuk membantu proses pengembangan dan pengujian robot secara virtual sebelum diterapkan pada perangkat keras sebenarnya. ROS 2 digunakan sebagai sistem wkomunikasi dan pengendali robot, Gazebo digunakan untuk membuat lingkungan simulasi dan menguji pergerakan robot, sedangkan RViz digunakan untuk menampilkan visualisasi data sensor dan informasi robot. Pada praktikum ini, lingkungan pengembangan robot berhasil dipersiapkan menggunakan Ubuntu
24.04, ROS 2 Jazzy, dan Gazebo Harmonic. Gazebo dan RViz juga berhasil dijalankan. Tahapan ini menjadi dasar untuk mengembangkan simulasi robot lebih lanjut, termasuk pengujian pergerakan, sensor, serta persiapan integrasi dengan perangkat keras seperti ESP32, motor DC, encoder, kamera, dan IMU.








