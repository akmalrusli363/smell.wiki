![Lima prinsip SOLID beserta kepanjangannya](img/solid-principles.png "Lima prinsip SOLID beserta kepanjangannya")

Di dalam paradigma konsep pemrograman OOP (Object-Oriented Programming), **SOLID Principles** adalah lima prinsip penting dalam software design yang memastikan agar mudah dimengerti, fleksibel, adaptif dan mudah dalam segi maintenance. Prinsip SOLID ini dibuatkan oleh [Robert C. Martin](https://en.wikipedia.org/wiki/Robert_Cecil_Martin)

Terdapat 5 prinsip **SOLID** antara lain:
- **S**ingle Responsibility Principle (SRP)
- **O**pen/Closed Principle (OCP)
- **L**iskov Subtitution Principle (LSP)
- **I**nterface Segregation Principle (ISP)
- **D**ependency Inversion Principle (DIP)

## Single Responsibility Principle (SRP)

Dalam prinsip *Single Responsibility Principle*, setiap abstraksi/class yang dibuatkan dalam suatu software design hanya boleh memegang 1 tanggung jawab saja. Tujuan dari prinsip ini adalah untuk mencegah adanya perubahan di berbagai bagian dikarenakan adanya berbagai alasan, misalnya pada perubahan fitur pada satu bagian ataupun perubahan struktur pada bagian lainnya.

Salah satu contoh kasus sederhana yang melanggar prinsip SRP adalah class `Rectangle.java` yang berisikan rumus, dan penggambaran bentuk persegi. Class ini mempunyai method `area()`, `perimeter()`, dan `draw()`.

```java
public class Rectangle {
  public double area() {
    // obtain rectangle area
  }
  public double perimeter() {
    // obtain rectangle perimeter
  }
  public void draw(boolean fillShape) {
    // draw rectangle
  }
}
```

Class ini melanggar prinsip SRP karena class `Rectangle` harus menanggung 


## Open/Closed Principle (OCP)

> "Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification"
> 
>  -- Robert C. Martin

Prinsip ini disebutkan bahwa modul/class/abstraksi dapat ditambahkan fitur sebanyak-banyaknya tanpa harus menyentuh code-code yang telah kita kerjakan sebelumnya. Prinsip ini bertujuan agar class yang sudah dibuatkan sebelumnya tidak mengalami perubahan karena adanya penambahan class/object baru.

Salah satu contoh kasus yang tentunya melanggar prinsip OCP adalah pada saat menentukan behavior/logic dari suatu object berdasarkan type/class yang diinginkan dari user dari class [ShapePrinter.java](../tree/master/src/fowler/oo_abusers/switch_statements/before/ShapePrinter.java) dan [CharNeededCounter.java](../tree/master/src/fowler/oo_abusers/switch_statements/before/CharNeededCounter.java).

```java
if(shape.equalsIgnoreCase("square")){
  ...
} else if(shape.equalsIgnoreCase("triangle")){
  ...
} else {
  ...
}
```

Kedua class tersebut tentunya akan melanggar OCP. Bayangkan bila ada tipe `Shape` baru yang perlu dibuat, tentu saja akan bertambah lagi `if` di masing-masing `ShapePrinter` dan `CharNeededCounter`.

Misal bertambah logic shape `Circle`. Violasi OCP terjadi di 2 class tersebut.

```java
if(shape.equalsIgnoreCase("square")){
  ...
} else if(shape.equalsIgnoreCase("triangle")){
  ...
} else if(shape.equalsIgnoreCase("circle")){
  ...
} else {
  ...
}
```

Di dalam contoh ini, if-else square dan triangle ada di 2 class. Pada kondisi nyata bila hal ini dibiarkan terjadi, if-else square dan triangle akan terus beranak-pinak bila ada kebutuhan logic lain.

Salah satu cara tepat dalam menerapkam prinsip OCP adalah dengan [mengubah **Type Code** menjadi **Subclasses**](https://sourcemaking.com/refactoring/replace-type-code-with-subclasses) dengan membuatkan abstract class sesuai typenya beserta subclassnya yang diextend dari abstract superclass yang dibuat dan [mengubah Conditional statement menjadi Polymorphism](https://sourcemaking.com/refactoring/replace-conditional-with-polymorphism) dengan cukup memanggil abstract method yang sudah diimplementasikan di masing-masing subclass sehingga jika ada jenis/type/variasi baru, misalkan `Circle`, kita tinggal buatkan class dengan melakukan extends dari class `Shape`.

## Liskov Subtitution Principle (LSP)

> "Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program."

Dalam prinsip *Liskov Subtitution Principle*, setiap object dalam abstraksi/class dapat digantikan dengan object dalam subclassnya tanpa harus mengubah behavior/jalannya suatu program.

Misal terdapat hierarki class yang meliputi Unggas dimana dalam unggas terdapat Ayam, dan Bebek. Secara deklaratifnya, struktur class ini terdefinisikan sebagai berikut:

```java
public abstract class Unggas {
  private int kaki = 2;
  private String warna = "putih";
  public abstract void makan();
  public abstract String bunyi();
}

public class Ayam extends Unggas {
  public void makan() {
    System.out.println("Makan cacing dan biji");
  }
  public String bunyi() {
    return "kukuruyuk (berkokok)";
  }
}

public class Bebek extends Unggas {
  public void makan() {
    System.out.println("Makan rumput dan serangga");
  }
  public String bunyi() {
    return "kwek kwek";
  }
}
```

Dalam kasus ini, ketika suatu class ingin mendeklarasikan objek Unggas berjenis apapun (baik Ayam ataupun Bebek) dan memanggil behaviour secara umum, class cukup memanggil method abstract yang telah dideklarasikan oleh masing-masing subclassnya tanpa harus menentukan jenis apa yang harus dipilih untuk berinteraksi. Misalnya:

```java
// benar dan dapat menerapkan prinsip polymorphism dengan tepat
Unggas ternakUnggas = new Ayam();
...
ternakUnggas.makan();
```

## Interface Segregation Principle (ISP)

> "Many client-specific interfaces are better than one general-purpose interface."
> 
>   -- Robert C. Martin

Prinsip ini menegaskan bahwa interface hanya berisikan deklarasi method-method yang akan dipakai sesuai kebutuhan class pemakainya. Hal ini tentunya mencegah adanya interface yang terlalu besar dan memaksakan class-class pemakainya untuk memakai semua method yang dideklarasikan meski tidak semua class memerlukannya.

Salah satu contoh penerapan prinsip yang salah, adalah kasus dimana terdapat interface `HewanTernak` dimana interface ini berisikan method-method yang akan dipakai oleh hewan ternak baik Ayam dan Sapi.

```java
public interface HewanTernak {
  // Untuk ayam
  public Egg layEgg();
  public boolean hatchEgg(Egg egg);
  // Untuk sapi
  public Milk produceMilk();
}

public class Ayam implements HewanTernak {
  public Egg layEgg() {
    // lay an egg
  }
  public boolean hatchEgg(Egg egg) {
    // tetaskan telur (jika dibuahkan akan menetas)
  }
  public Milk produceMilk() {
    throw new Exception("Ayam mana bisa menghasilkan susu");
  }
}

public class Sapi implements HewanTernak {
  public Egg layEgg() {
    throw new Exception("Sapi mana bisa bertelur");
  }
  public boolean hatchEgg(Egg egg) {
    throw new Exception("Sapi mana bisa tetasi telur");
  }
  public Milk produceMilk() {
    // produksi susu dari sapi
  }
}
```

Pada contoh code tersebut, terdapat pelanggaran dimana Ayam harus menerima method-method penghasil susu sedangkan Sapi harus menerima method-method untuk bertelur padahal sapi tersebut tidak dapat menghasilkan telur. Keduanya tentunya mau tak mau harus menolak method yang tidak ia maui misalnya pada class `Sapi` harus menolak method `layEgg()` dan `hatchEgg()` karena tidak bisa bertelur.

Smell ini tentunya merujuk pada [Rebellious Hierarchy](Hierarchy#rebellious-hierarchy) ataupun [Refused Bequest](Object-Orientation-Abusers#refused-bequest) karena class harus menolak inheritance dari class lain.

Salah satu jalan keluarnya adalah dengan memecahkan interface `HewanTernak` menjadi 2 interface yaitu `Penelur` dan `PenghasilSusu` dimana masing-masing interface dapat dipakai pada class-class yang memerlukannya (seperti interface `Penelur` pada class `Ayam` dan burung-burungan).

```java
public interface Penelur {
  // Anggap ada object bernama Egg
  public Egg layEgg();
  public boolean hatchEgg(Egg egg);
}

public interface PenghasilSusu {
  public Milk produceMilk();
}

public class Ayam implements Penelur {
  public Egg layEgg() {
    // lay an egg
  }
  public boolean hatchEgg(Egg egg) {
    // tetaskan telur (jika dibuahkan akan menetas)
  }
}

public class Sapi implements PenghasilSusu {
  public Milk produceMilk() {
    // produksi susu dari sapi
  }
}
```

Sebagai contoh penerapan ISP yang tepat adalah kasus interface `Penelur` dan `PenghasilSusu` pada class `Ayam` dan `Sapi` dimana interface `Penelur` diaplikasikan pada class `Ayam` dan `PenghasilSusu` diterapkan pada class `Sapi`. Pemakaian interface dengan method yang tepat tentunya mempermudah pemakaian kembali pada class-class yang baru sesuai kebutuhan mereka masing-masing tanpa adanya pemaksaan dari interface tersebut.


## Dependency Inversion Principle (DIP)

> A\. "High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g. interfaces)."
> 
> B\. "Abstractions should not depend on details. Details (concrete implementations) should depend on abstractions."
> 
>  -- Robert C. Martin

Prinsip ini memastikan bahwa class yang berada pada dasar hierarki (terutama abstract class) tidak boleh bergantung pada class-class implementasi dan sebaliknya, class-class seharusnya dan sebaiknya bergantung pada abstraksi (abstract class/interfaces) bukan pada class yang konkrit (mempunyai Object).

Hal ini tentunya bertujuan agar class tidak saling bergantung satu sama lain dan mengurangi tingkat coupling yang tinggi dan tentunya memaksimalkan modularization agar struktur hierarki dapat dikembangkan sesuai kebutuhan dan requirement.

![Direct class dependency vs with Dependency Inversion Principle](img/dependency-inversion.png "Direct class dependency vs with Dependency Inversion Principle")

Salah satu cara paling efektif dan efisien dalam menerapkan prinsip DIP (Dependency Inversion Principle) adalah dengan menggunakan `interface` dengan menyantumkan method-method yang akan dipakai oleh class penggunanya.

Pada contoh kasus class `OrderMakanan`, terdapat sebuah abstract class `Makanan` yang berisikan 2 subclass yaitu `NasiGoreng` dan `Indomie` yang sama-sama mempunyai method `serve()` namun mempunyai behavior yang berbeda-beda.

```java
/**
 *  Class yang berisikan menu-menu makanan
 */
public interface Makanan {
  public void serve();
}

public class NasiGoreng extends Makanan {
  @Override
  public void serve() {
    siapkanBahan();
    masak();
    serveOnPlate();
  }

  private void siapkanBahan() {
    // persiapkan bahan-bahan
  }
  private void masak() {
    // masak nasi goreng
  }
  private void serveOnPlate() {
    // sajikan di piring
  }
}

public class Indomie extends Makanan {
  @Override
  public void order() {
    rebusMie()
  }

  private void rebusMie() {
    // rebus mie instan
  }
}

/**
 *  Pesan makanan dari aplikasi
 */
public class OrderMakanan {
  Vector<Makanan> orderList = new Vector<>();

  public void tambahOrder(Makanan makanan) {
    orderList.add(makanan);
  }

  public void sajikanMakanan() {
    for (Makanan order : orderList) {
      // panggilkan method objek Makanan tanpa harus mengetahui jenisnya
      order.serve();
    }
  }
}
```

Dimana class `OrderMakanan` memanggil referensi object `Makanan` melalui method `serve()` yang terdeklarasi pada interface untuk keperluan penyajian tanpa mempedulikan dan mengetahui variasi-variasi class yang ada dalam object tersebut.

Selain itu, interface `Makanan` tidak bergantung pada class-class implementasinya karena class cukup melakukan *polymorphism method call* dimana object yang terasosiasikan dengannya akan menjalankan method tersebut secara mandiri sesuai variasi yang dideklarasikan (sesuai prinsip Liskov Subtitution Principle (LSP)).


## Referensi

- Robert C. Martin. "Design Principles and Design Patterns", 2000.
- Robert C. Martin, "The Principle of Object-Oriented Design", http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod (diambil pada prinsip SOLID)
- Galih L. Prakoso, "Prinsip SOLID - Penjelasan langsung beserta contohnya", https://www.galihlprakoso.com/2019/01/prinsip-solid-penjelasan-beserta-contohnya.html