# My Servlet Project

Ini adalah project servlet sederhana menggunakan Apache Tomcat dengan dukungan Maven.

## Struktur Project

```
MyServletProject/
├── pom.xml                     # File konfigurasi Maven
├── build.xml                    # File build untuk Apache Ant (legacy)
├── src/
│   └── main/
│       ├── java/               # Source code Java
│       │   └── com/
│       │       └── example/
│       │           └── servlet/
│       │               └── HelloServlet.java
│       └── webapp/             # File web
│           ├── index.html      # Halaman utama
│           └── WEB-INF/
│               └── web.xml     # Konfigurasi web
└── README.md                   # Dokumentasi project
```

## Persyaratan

- Java Development Kit (JDK) 8 atau lebih tinggi
- Apache Tomcat 9.x
- Apache Maven 3.x (untuk build dengan Maven)
- Apache Ant (opsional, untuk build dengan Ant)

## Cara Kompilasi dan Deploy

### Menggunakan Maven (Direkomendasikan)

1. Pastikan Apache Maven sudah terinstal dan tersedia di PATH
2. Buka terminal dan navigasi ke direktori project
3. Jalankan perintah berikut untuk kompilasi dan membuat file WAR:
   ```
   mvn clean package
   ```
4. File WAR akan tersedia di folder `target/MyServletProject.war`
5. Untuk deploy ke Tomcat, salin file WAR ke direktori webapps Tomcat:
   ```
   cp target/MyServletProject.war [path-to-tomcat]/webapps/
   ```
6. Atau gunakan plugin Tomcat Maven untuk deploy (perlu konfigurasi tambahan):
   ```
   mvn tomcat7:deploy
   ```

### Menggunakan Apache Ant

1. Pastikan Apache Ant sudah terinstal dan tersedia di PATH
2. Buka terminal dan navigasi ke direktori project
3. Jalankan perintah berikut untuk kompilasi:
   ```
   ant compile
   ```
4. Untuk membuat file WAR:
   ```
   ant dist
   ```
5. Untuk deploy ke Tomcat:
   ```
   ant deploy
   ```

### Deploy Manual

1. Kompilasi file Java:
   ```
   javac -cp "[path-to-tomcat]/lib/servlet-api.jar" -d build src/main/java/com/example/servlet/HelloServlet.java
   ```
2. Buat struktur direktori di dalam folder `build`:
   ```
   mkdir -p build/WEB-INF/classes
   ```
3. Salin file class ke direktori yang sesuai:
   ```
   cp -r build/com build/WEB-INF/classes/
   ```
4. Salin file web.xml dan index.html:
   ```
   cp src/main/webapp/WEB-INF/web.xml build/WEB-INF/
   cp src/main/webapp/index.html build/
   ```
5. Buat file WAR:
   ```
   jar -cvf MyServletProject.war -C build .
   ```
6. Salin file WAR ke direktori webapps Tomcat:
   ```
   cp MyServletProject.war [path-to-tomcat]/webapps/
   ```

## Cara Menjalankan

1. Pastikan Tomcat sudah berjalan
2. Buka browser dan akses: http://localhost:8080/MyServletProject/
3. Klik link "Kunjungi Servlet" untuk mengakses servlet

## Troubleshooting

- Jika terjadi error saat kompilasi, pastikan classpath sudah benar
- Jika aplikasi tidak muncul setelah deploy, periksa log Tomcat di `[tomcat-home]/logs/catalina.out`
- Pastikan port 8080 tidak digunakan oleh aplikasi lain
- Untuk masalah dengan Maven, jalankan `mvn clean` dan coba build ulang"# Web-Programming-Semest-5" 
