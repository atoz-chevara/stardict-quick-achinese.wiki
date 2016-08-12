Selamat datang di wiki stardict-quick-achinese!

Pada wiki ini akan di jelaskan bagaimana cara menyunting kamus bahasa Aceh di StarDict.
Silahkan unduh [Kamus umum Indonesia - Aceh](http://acehbooks.org/pdf/ACEH_03182.pdf)
sebagai referensi.

Fork terlebih dahulu repositori stardict-quick-achinese ke akun github Anda:

[https://github.com/atoz-chevara/stardict-quick-achinese/fork](https://github.com/atoz-chevara/stardict-quick-achinese/fork)

Kemudian clone repositori yang telah Anda fork:

    $ git clone git@github.com:user-anda/stardict-quick-achinese.git

Pasang aplikasi `stardict` dan `stardict-tools`:

    $ sudo apt-get install -y stardict stardict-tools

Rename berkas `ace-indonesian.dict.dz` menjadi `ace-indonesian.dict.gz`, kemudian ekstrak:

    $ mv ace-indonesian.dict.dz ace-indonesian.dict.gz;gunzip ace-indonesian.dict.gz

Hasilnya seperti ini:

    $ tree ../
    ../
    └── stardict-quick-achinese
        ├── ace-indonesian.dict
        ├── ace-indonesian.idx
        ├── ace-indonesian.ifo
        ├── LICENSE
        └── README
    
    1 directory, 5 files

Jalankan aplikasi `stardict-editor`, decompile berkas `ace-indonesian.ifo` untuk menghasilkan berkas `ace-indonesian.txt`, kemudian rename berkas tersebut:

    $ mv ace-indonesian.txt ace-indonesian.tab

Lakukan perubahan/penyuntingan pada berkas `ace-indonesian.tab`:

    $ nano ace-indonesian.tab

Setelah melakukan perubahan/penyuntingan, compile kembali berkas `ace-indonesian.tab`,
kemudian hapus berkas tersebut:

    $ rm ace-indonesian.tab

Commit dan push hasil pekerjaan Anda, dan lakukan *New pull request*



