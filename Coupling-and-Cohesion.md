![Coupling vs Cohesion](img/coupling-cohesion/coupling-and-cohesion.png "Coupling vs Cohesion")

Coupling dan Cohesion adalah 2 prinsip penting dalam Software Engineering dalam membangun sebuah software design.

Secara definitif, **Coupling** merupakan ketergantungan modul satu dengan modul yang lain sedangkan **Cohesion** merupakan keterikatan fungsi-fungsi di dalam satu modul.

![Coupling and Cohesion in Modularization](img/coupling-cohesion/module-coupling-cohesion.png "Coupling and Cohesion in Modularization")

Untuk menciptakan software design yang baik dan benar terutama dalam modularitas, setiap class/abstraksi harus memiliki **tingkat coupling yang rendah dan kohesi yang tinggi** yang menandakan bahwa class tersebut mempunyai tanggungjawab yang sesuai, function dan member yang saling berinteraksi satu sama lain tanpa bergantung pada class lain.

## Coupling

![Coupling levels](img/coupling-cohesion/coupling.png "Coupling levels")

**Coupling** merupakan ketergantungan modul satu dengan modul yang lain. Coupling juga menandakan bahwa suatu abstraksi bergantung dengan abstraksi lain.

Dalam Coupling, terdapat 6 tingkatan coupling antara lain:

- [Data Coupling](#Data-Coupling)
- [Stamp Coupling](#Stamp-Coupling)
- [Control Coupling](#Control-Coupling)
- [External Coupling](#External-Coupling)
- [Common Coupling](#Common-Coupling)
- [Content Coupling](#Content-Coupling)

### Data Coupling

Data coupling adalah tingkatan coupling dimana komunikasi antar module/class dilakukan dengan melakukan transmisi setiap data-data (termasuk data primitifnya) dari class yang akan dipass.

Misal terdapat passing mahasiswa untuk dipass ke daftar absensi kelas, untuk melakukan passing data mahasiswa (hanya nama dan NIM) sebagai parameternya ke class lain.

Untuk melakukan komunikasi antar class pada tingkatan coupling ini, maka cara termudahnya adalah dengan hanya menyertakan identitas penting saja ke Object yang akan dipass.

```java
public class Mahasiswa {
  private String nama;
  private long nim;
  private float ipk; // dan lain-lainnya

  public Mahasiswa(String nama, long nim) {
    this.nama = nama;
    this.nim = nim;
  }

  // method setter getter beserta behaviour
}

public class Kelas {
  private Vector<Mahasiswa> mahasiswa;

  // Gunakan primitive data types
  private void addMahasiswa(String nama, long nim) {
    daftarMahasiswa.add(new Mahasiswa(nama, nim));
  }
}
```

Meski tingkatan ini secara teoretis disebut sebagai tingkatan terbaik dan terendah dalam level coupling, namun melakukan passing data primitive bagi sebagian developer (terutama yang sangat mengandalkan clean code), tingkatan ini malah dianggap terlalu *barbar* karena harus mengubah data yang perlu diinput jika ada penambahan/pengurangan member yang dibutuhkan dari class tersebut.


### Stamp Coupling

Stamp coupling adalah tingkatan coupling dimana komunikasi antar module/class dilakukan dengan melakukan transmisi object class (termasuk data dan behaviour) dari class yang akan dipass.

Misal terdapat passing mahasiswa untuk dipass ke daftar absensi kelas, maka class akan melakukan passing Object mahasiswa (termasuk nama, NIM, dan behaviour-behaviournya) sebagai parameter ke class referensinya.

```java
public class Mahasiswa {
  private String nama;
  private int nim;
  private float ipk; // dan lain-lainnya

  // method setter getter beserta behaviour
}

public class Kelas {
  private Vector<Mahasiswa> daftarMahasiswa;

  // Passing object class langsung
  private void addMahasiswa(Mahasiswa mahasiswa) {
    daftarMahasiswa.add(mahasiswa);
  }
}
```

Tingkatan coupling ini dalam segi keamanan object class, menimbulkan kekhawatiran jika terdapat method-method penting dan berbahaya yang dicantumkan dalam object tersebut disalahgunakan oleh class lain. Selain itu, tingkatan coupling ini hanya disarankan bagi developer yang benar-benar mempertimbangkan sebaik mungkin agar object class tersebut tidak disalahgunakan oleh class lain dan tidak dilakukan oleh *lazy developers*.

#### Contoh Good Practice dalam Stamp Coupling

Jika developer ingin menghindari adanya penyalahgunaan object class kepada class lain, terdapat salah satu cara menarik untuk menghindari terjadinya penyalahgunaan object class yaitu dengan membuatkan class baru sebagai Data Class untuk passing field-field yang akan digunakan oleh class lain sebagai berikut:

```java
public class Mahasiswa {
  private String nama;
  private int nim;
  private float ipk; // dan lain-lainnya

  // method setter getter beserta behaviour

  public DataMahasiswa getDataMahasiswa() {
    return new DataMahasiswa(nama, nim);
  }
}

// Data class untuk passing data saja (sebagai data structure)
public class DataMahasiswa {
  private final String nama; // lengkap dengan getter
  private final int nim; // lengkap dengan getter

  public DataMahasiswa(String nama, int nim) {
    this.nama = nama;
    this.nim = nim;
  }
}

public class Kelas {
  private Vector<DataMahasiswa> daftarMahasiswa;

  // Lakukan passing dengan data class
  private void addMahasiswa(DataMahasiswa mahasiswa) {
    daftarMahasiswa.add(mahasiswa);
  }

  // Atau panggilkan method untuk return field-field member mahasiswa
  private void addMahasiswa(Mahasiswa mahasiswa) {
    daftarMahasiswa.add(mahasiswa.getData());
  }
}
```

Contoh teknik ini juga setidaknya dapat mencegah cyclic dependency dengan melakukan delegasi beberapa variabel kepada data class untuk diproses oleh data lain tanpa harus mengubah behaviour yang telah ada sebelumnya.


### Control Coupling

Control coupling adalah tingkatan coupling dimana komunikasi antar module/class dilakukan dengan memanfaatkan control statement untuk mengatur komunikasi ke module/class lain ataupun jalannya eksekusi module/class lain.

Salah satu contoh kasus yang menggunakan Control Coupling adalah pemakaian design pattern Factory pada class `ShapeFactory` sebagai berikut:

```java
public abstract class Shape {
  public abstract void draw();
}

public class ShapeFactory {
  public Shape newShape(String shapeType) {
    if(shapeType.equalsIgnoreCase("square")){
      return new Square();
    } else if(shapeType.equalsIgnoreCase("triangle")){
      return new Triangle();
    } else if (shapeType.equalsIgnoreCase("circle")){
      return new Circle();
    } else {
      throw new Exception("No shape generated!");
    }
  }
}

public class Square extends Shape {
  public void draw() {
    // draw square
  }
}

public class Triangle extends Shape {
  public void draw() {
    // draw triangle
  }
}

public class Circle extends Shape {
  public void draw() {
    // draw circle
  }
}
```

Dependensi class antar `Shape`, `Square`, `Triangle`, dan `Circle` terjadi bersamaan di sebuah selection statement. Penentuan object `Shape` bergantung pada inputan user di class `ShapeFactory` dimana inputan tertentu akan menghasilkan object class baru dengan varian class yang tersedia.


### External Coupling

External Coupling adalah tingkat coupling yang memanfaatkan elemen global data tunggal, communication protocol, atau device interface yang sama pada kedua module/class.


### Common Coupling

Common Coupling adalah tingkat coupling yang memanfaatkan elemen global data structure yang sama pada kedua module/class.

Salah satu contoh pemakaian Common Coupling adalah class `NomorTelepon`, `SMS` dan `Telepon` dimana `SMS` dan `Telepon` sama-sama mengambil data structure yang sama dari `NomorTelepon`.

```java
public class NomorTelepon {
  public String nomorTelepon;
  public boolean inCall = false;
  public long NIK;

  public NomorTelepon(String nomorTelepon){
    this.nomorTelepon = nomorTelepon;
  }
}

public class RegistrasiNomorTelepon {

  public static NomorTelepon daftarNomorTelepon(String nomorTelepon, long NIK) {
    NomorTelepon telepon = new NomorTelepon();
    telepon.nomorTelepon = nomorTelepon;
    telepon.NIK = NIK;
  }

}

public class Telepon {
  private NomorTelepon myPhone;
  private String nomorTujuan;

  public Telepon(String nomorTelepon) {
    myPhone = new NomorTelepon();
    myPhone.nomorTelepon = nomorTelepon;
  }

  public void panggil(String nomorTujuan) {
    this.nomorTujuan = nomorTujuan;
    myPhone.inCall = true;
  }

  public void stop() {
    this.nomorTujuan = "";
    myPhone.inCall = false;
  }
}
```

### Content Coupling

Contont Coupling adalah tingkat coupling dimana kedua modul/class saling berbagi function untuk perpindahan data ataupun mengubah jalan program yang dijalankan.

Tingkatan coupling ini **jangan kalian aplikasikan sama sekali** dalam pemrograman karena tingkat coupling ini sangat mempengaruhi jalannya modul/class lain dan mempersulit modularitas class-class yang dibuat.

Contoh dalam kasus ini adalah class `Calculator` dengan `OperasiMatematika` dimana setiap kali kalkulator memerlukan perhitungan, harus menyerahkan pada class `OperasiMatematika` untuk diperoleh hasilnya.

```java
public class Line {
  private Point start, end;
  ...
  public Point getStart() { return start; }
  public Point getEnd()  { return end; }
}

public class Arch {
  private Line baseline;
  ...
  void slant(int newY)
  {
    Point theEnd = baseline.getEnd();
    theEnd.setLocation(theEnd.getX(),newY);
  }
}
```

## Cohesion

![Cohesion levels](img/coupling-cohesion/cohesion.png "Cohesion levels")

**Cohesion** merupakan keterikatan fungsi-fungsi di dalam satu modul. Dalam software engineering, tingkatan Cohesion dilihat dari seberapa banyaknya ikatan dan akurnya pemakaian function dalam class.

Dalam Cohesion, terdapat 7 tingkatan coupling antara lain:

- [Functional Cohesion](#Functional-Cohesion)
- [Sequential Cohesion](#Sequential-Cohesion)
- [Communication Cohesion](#Communication-Cohesion)
- [Procedural Cohesion](#Procedural-Cohesion)
- [Temporal Cohesion](#Temporal-Cohesion)
- [Logical Cohesion](#Logical-Cohesion)
- [Coincidental Cohesion](#Coincidental-Cohesion)

Untuk mempermudah identifikasi jenis cohesion, terdapat ilustrasi pengelompokan derajat kohesi sebuah class dalam diagram dibawah:

![Degree of Cohesion diagram](img/coupling-cohesion/degree-of-cohesion.jpg "Degree of Cohesion diagram")

### Functional Cohesion

Merupakan tingkat cohesion dimana setiap elemen dan function dalam class saling berinteraksi dan terhubung satu sama lain untuk keperluan 1 operasi class.

Salah satu contoh pemakaian Functional Cohesion adalah proses billing dimana dalam kegiatan Billing, terdapat proses perhitungan billing dan kalkulasi tarif yang dijalankan bersamaan dengan jalannya billing tersebut.

```java
public class Billing {
  private boolean inBillingState = false;
  private LocalDateTime startBilling, endBilling;
  private static final BASE_FARE = 5000, HALF_HOUR_FARE = 1500;

  public Billing() {
    startBilling();
  }

  public int getFinalBillAmount() {
    stopBilling();
    Duration durasi = getInterval(startBilling, endBilling);
    return getBillingAmount(durasi);
  }

  public void startBilling() {
    startBilling = LocalDateTime.now();
    setBillingState(true);
  }

  public void stopBilling() {
    endBilling = LocalDateTime.now();
    setBillingState(false);
  }

  private void setBillingState(boolean billingState) {
    this.inBillingState = billingState
  }

  public int getBillingAmount(Duration duration) {
    return BASE_FARE + (HALF_HOUR_FARE * (duration.getSeconds() / (30 * 60)));
  }

  public Duration getCurrentInterval() {
    getInterval(startBilling, LocalDateTime.now());
  }

  private Duration getInterval(LocalDateTime start, LocalDateTime end) {
    return Duration.between(start, end);
  }
}
```

### Sequential Cohesion

Merupakan tingkat cohesion dimana hasil dari jalannya function tersebut dapat dimanfaatkan oleh function lain (misal perpindahan data antar function).

Contoh dari Sequential Cohesion adalah prosedur pengambilan data set dengan melakukan query ke database.

```java
public class DataSets {
  public static Query performQuery(String selectQuery, String fromDatabase, String qualificator, String sortBy) {
    String query = String.format("SELECT %s FROM %s WHERE %s GROUP BY %s",
                    selectQuery, fromDatabase, qualificator, sortBy);
    return Query.execute(query);
  }

  public static Result getResultSet(Query query) {
    Result result = new Result();
    for (Row data : query.getRows()) {
      ResultRow rows = new ResultRow();

      for (Column fields : data) {
        rows.add(fields);
      }

      result.addRow(rows);
    }
    return result;
  }

  public static Result getDataSet(String selectQuery, String fromDatabase, String qualificator, String sortBy) {
    Query q = performQuery(selectQuery, fromDatabase, qualificator, sortBy);
    return getResultSet(q);
  }
}
```

### Communication Cohesion

Merupakan tingkat cohesion dimana function-function tersebut dijalankan dari input yang sama atau menghasilkan output data yang sama.

```java
public class StudentDataViewer {
  public static String getStudentDataID(Student st) {
    return String.format("%s - (%d)", st.nama, st.nim);
  }

  public static String getStudentInfo(Student st) {
    StringBuilder sb = new StringBuilder();
    sb.append("Nama    : " + st.nama);
    sb.append("NIM     : " + st.nim);
    sb.append("IPK     : " + st.ipk);
    sb.append("Semester: " + st.semester);
    return sb.toString();
  }

  public static String getStudentBiodata(Student st) {
    // tampilkan biodata student
  }
}
```

### Procedural Cohesion

Merupakan tingkat cohesion dimana penempatan-penempatan function dalam satu tempat diurutkan sesuai urutan eksekusi dalam class tersebut.

```java
public class Absensi {
  private Scanner scan = new Scanner(System.in);
  private boolean absensiSedangBerjalan = false;
  private ArrayList<Mahasiswa> daftarMahasiswa;
  private ArrayList<boolean> kehadiranMahasiswa;

  private void tampilkanDaftarAbsensi() {
    // cetak absensi mahasiswa (no, nama, hadir/tidak)
    for (int i = 0; i < daftarMahasiswa.size(); i++) {
      System.out.printf("%d. (%d) - %s: %b\n", i+1, daftarMahasiswa.get(i).getNIM(), daftarMahasiswa.get(i).getNama(), kehadiranMahasiswa.get(i));
    }
  }

  private void selesaiAbsensi() {
    absensiSedangBerjalan = false;
  }

  private void setAbsensi() {
    for (int i = 0; i < daftarMahasiswa.size(); i++) {
      System.out.printf("Set kehadiran (%d) - %s: ", daftarMahasiswa.get(i).getNIM(), daftarMahasiswa.get(i).getNama());
      boolean hadir = scan.nextBoolean();
      kehadiranMahasiswa.set(i, hadir);
    }
  }

  private void mulaiAbsensi() {
    absensiSedangBerjalan = true;
  }

  public static void main(String[] args) {
    mulaiAbsensi();
    setAbsensi();
    selesaiAbsensi();
    tampilkanDaftarAbsensi();
  }
}
```

### Temporal Cohesion

Merupakan tingkat cohesion dimana penempatan-penempatan function dalam satu tempat dilakukan agar function-function tersebut dijalankan secara bersamaan dalam class tersebut.

Salah satu contoh code temporal cohesion adalah pada prosedur operasional database/server dimana semuanya dijalankan bersamaan tanpa mempedulikan urutan yang harus dijalankan.

```java
public class DatabaseServer {
  private Logger logger;
  public void startServer() {
    startMySQL();
    startPHP();
    startNginx();
    setLoggerState(true);
  }

  public void stopServer() {
    stopMySQL();
    stopNginx();
    setLoggerState(false);
    stopPHP();
  }

  public void setLoggerState(boolean status) {
    if (status == true) {
      logger.start();
    } else {
      logger.stop();
    }
  }

  private void startPHP() { ... }

  private void stopPHP() { ... }

  private void startNginx() { ... }

  private void stopNginx() { ... }

  private void startMySQL() { ... }

  private void stopMySQL() { ... }
}
```

### Logical Cohesion

Merupakan tingkat cohesion dimana penempatan-penempatan function dalam satu tempat disesuaikan dengan tanggungjawab secara logis dalam keberadaan class tersebut.

Contohnya adalah cara menampilkan absensi Mahasiswa dan Dosen.

```java
public class DaftarBinusian {
  public ArrayList<Mahasiswa> getMahasiswaList() {
    // tampilkan daftar mahasiswa
  }

  public ArrayList<Mahasiswa> getDosenList(i) {
    // tampilkan daftar dosen
  }

  public ArrayList<Mahasiswa> getKaryawanList(i) {
    // tampilkan daftar karyawan
  }
}
```

### Coincidental Cohesion

Merupakan tingkat cohesion terendah dan terburuk dimana penempatan-penempatan function dalam satu tempat dalam class terjadi karena ketidaksengajaan dan tidak memiliki hubungan relasi antar keduanya dalam class tersebut.

Contohnya adalah class yang menampung berbagai macam utilitas tanpa mengetahui pengelompokan function tersebut.

```java
public class Utility {
  public void printDuaKata(String kata1, String kata2){
    System.out.println(kata1 + " " + kata2);
  }

  public boolean ganjilAtauGenap(int angka) {
    return (angka % 2) != 0;
  }

  public void printDaftarNama(ArrayList<String> daftarNama) {
    for (String nama : daftarNama) {
      System.out.println("- " + nama);
    }
  }
}
```


## Referensi

- GeeksForGeeks, Software Engineering: Coupling and Cohesion, https://www.geeksforgeeks.org/software-engineering-coupling-and-cohesion/
- JavaAtPoint, Software Engineering: Coupling and Cohesion, https://www.javatpoint.com/software-engineering-coupling-and-cohesion/
- The University of North Carolina (Computer Science), Coupling, https://www.cs.unc.edu/~stotts/COMP145/coupling.html
