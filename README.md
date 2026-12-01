#include <iostream>
#include <string>
using namespace std;

int main() {
    // ===== VARIABEL UTAMA =====
    int lebarBar = 25;
    int benih = 7;   // pengganti rand(): berubah tiap ronde lewat operasi aritmatika
    string namaAksi[3] = {"SERANG", "PERISAI", "CURI HP"};
    string garisGanda = "==================================================";
    string garisStrip = "--------------------------------------------------";
    string masukan;
    string mainLagi;
    bool lagi = true;

    // ===== LAYAR JUDUL =====
    for (int i = 0; i < 30; i++) {
        cout << endl;
    }
    cout << "        ____  _   _ _____ _     " << endl;
    cout << "       |  _ \\| | | | ____| |    " << endl;
    cout << "       | | | | | | |  _| | |    " << endl;
    cout << "       | |_| | |_| | |___| |___ " << endl;
    cout << "       |____/ \\___/|_____|_____|" << endl;
    cout << "   _____  _    _  _______ ___ _  __" << endl;
    cout << "  |_   _|/ \\  | |/ /_   _|_ _| |/ /" << endl;
    cout << "    | | / _ \\ | ' /  | |  | || ' / " << endl;
    cout << "    | |/ ___ \\| . \\  | |  | || . \\ " << endl;
    cout << "    |_/_/   \\_\\_|\\_\\ |_| |___|_|\\_\\" << endl;
    cout << endl;
    cout << "        ===  Serang - Perisai - Curi HP  ===" << endl;
    cout << endl;
    cout << garisGanda << endl;
    cout << "                   AYO BERMAIN" << endl;
    cout << garisGanda << endl;
    cout << "  SERANG   mengalahkan CURI HP" << endl;
    cout << "  PERISAI  menahan SERANG, lemah vs CURI HP" << endl;
    cout << "  CURI HP  menembus PERISAI, kalah vs SERANG" << endl;
    cout << garisGanda << endl;
    cout << endl;
    cout << "   Mulai dengan HP 100 dan Energi 40. HP habis = kalah!" << endl;
    cout << endl;
    cout << "   Tekan ENTER untuk lanjut...";
    getline(cin, masukan);

    // ===== PERULANGAN TANDING ULANG =====
    do {
        int hpPemain = 100, energiPemain = 40;
        int hpLawan = 100, energiLawan = 40;
        int aksiPemain = 0, aksiLawan = 0;
        int ronde = 1;
        bool lanjut = true;

        // ===== PERULANGAN RONDE =====
        while (lanjut == true) {

            // ----- Bersihkan layar -----
            for (int i = 0; i < 30; i++) {
                cout << endl;
            }

            // ----- Panel status -----
            int dataBar[4] = {hpPemain, energiPemain, hpLawan, energiLawan};

            cout << garisGanda << endl;
            cout << "  DUEL TAKTIK  -  RONDE " << ronde << endl;
            cout << garisGanda << endl;

            for (int k = 0; k < 4; k++) {
                int nilai = dataBar[k];

                if (k == 0) {
                    cout << "  KAMU" << endl;
                }
                if (k == 2) {
                    cout << garisStrip << endl;
                    cout << "  LAWAN" << endl;
                }

                if (k % 2 == 0) {
                    cout << "   HP     ";
                } else {
                    cout << "   Energi ";
                }

                // bar dengan karakter ASCII
                int isi = nilai * lebarBar / 100;
                if (isi > lebarBar) {
                    isi = lebarBar;
                }
                if (nilai > 0) {
                    if (isi == 0) {
                        isi = 1;
                    }
                }
                cout << "[";
                for (int j = 0; j < isi; j++) {
                    cout << "#";
                }
                for (int j = 0; j < lebarBar - isi; j++) {
                    cout << "-";
                }
                cout << "] ";

                // rata kanan angka (lebar 3)
                if (nilai < 10) {
                    cout << "  ";
                } else if (nilai < 100) {
                    cout << " ";
                }
                cout << nilai;

                if (k % 2 == 0) {
                    cout << "/100";
                }
                cout << endl;
            }
            cout << garisGanda << endl;
            cout << endl;

            // ----- Menu aksi -----
            if (energiPemain >= 20) {
                cout << "  [1] SERANG    -20 Energi | 25 Damage, kalahkan Curi HP" << endl;
            } else {
                cout << "  [1] SERANG    Energi kurang (butuh 20)" << endl;
            }
            cout << "  [2] PERISAI   +25 Energi | Tahan Serang, lemah vs Curi HP" << endl;
            cout << "  [3] CURI HP   +0  Energi | Sedot 20 HP, tembus Perisai" << endl;
            cout << endl;

            // ----- Input aksi pemain (string + validasi) -----
            bool inputValid = false;
            do {
                cout << "  Pilih aksimu (1-3) -> ";
                getline(cin, masukan);

                if (masukan == "1") {
                    if (energiPemain >= 20) {
                        aksiPemain = 1;
                        inputValid = true;
                    } else {
                        cout << "  Energi kurang dari 20! Pilih Perisai (2) atau Curi HP (3)." << endl;
                    }
                } else if (masukan == "2") {
                    aksiPemain = 2;
                    inputValid = true;
                } else if (masukan == "3") {
                    aksiPemain = 3;
                    inputValid = true;
                } else {
                    cout << "  Input tidak valid! Masukkan angka 1, 2, atau 3." << endl;
                }
            } while (inputValid == false);

            // ----- Aksi lawan (pengganti rand) -----
            benih = (benih * 5 + hpPemain + hpLawan + energiPemain + energiLawan + ronde) % 97;
            if (energiLawan < 20) {
                aksiLawan = benih % 2 + 2;   // hanya 2 atau 3
            } else {
                aksiLawan = benih % 3 + 1;   // 1, 2, atau 3
            }

            // ----- Hitung hasil ronde -----
            string hasil = "";

            switch (aksiPemain) {
                case 1:
                    energiPemain -= 20;
                    if (aksiLawan == 1) {
                        energiLawan -= 20;
                        hpPemain -= 15;
                        hpLawan -= 15;
                        hasil = "Sama-sama menyerang! Keduanya kena 15 damage.";
                    } else if (aksiLawan == 2) {
                        energiLawan += 25;
                        hasil = "Seranganmu ketahan Perisai lawan! Energi lawan +25.";
                    } else {
                        hpLawan -= 25;
                        hasil = "KENA!! Lawan lengah saat mencuri HP, kena 25 damage!";
                    }
                    break;

                case 2:
                    energiPemain += 25;
                    if (aksiLawan == 1) {
                        energiLawan -= 20;
                        hasil = "Kamu berhasil menahan serangan lawan! Energi +25.";
                    } else if (aksiLawan == 2) {
                        energiLawan += 25;
                        hasil = "Keduanya bertahan dan sama-sama mengisi +25 Energi.";
                    } else {
                        hpPemain -= 20;
                        hpLawan += 20;
                        hasil = "Perisaimu ditembus! Lawan menyedot 20 HP milikmu.";
                    }
                    break;

                case 3:
                    if (aksiLawan == 1) {
                        energiLawan -= 20;
                        hpPemain -= 25;
                        hasil = "GAGAL! Kamu ketebas saat mencoba mencuri HP (-25 HP).";
                    } else if (aksiLawan == 2) {
                        energiLawan += 25;
                        hpLawan -= 20;
                        hpPemain += 20;
                        hasil = "BERHASIL! Kamu menembus perisai dan menyedot 20 HP lawan!";
                    } else {
                        hasil = "Sama-sama mencoba mencuri HP, kekuatan impas!";
                    }
                    break;
            }

            // ----- Batas HP 0 - 100 (pengganti max/min) -----
            if (hpPemain < 0) {
                hpPemain = 0;
            }
            if (hpPemain > 100) {
                hpPemain = 100;
            }
            if (hpLawan < 0) {
                hpLawan = 0;
            }
            if (hpLawan > 100) {
                hpLawan = 100;
            }

            // ----- Tampilkan hasil ronde -----
            cout << endl;
            cout << garisStrip << endl;
            cout << "  Kamu   : " << namaAksi[aksiPemain - 1] << endl;
            cout << "  Lawan  : " << namaAksi[aksiLawan - 1] << endl;
            cout << endl;
            cout << "  -> " << hasil << endl;
            cout << garisStrip << endl;

            int hpAkhir[2] = {hpPemain, hpLawan};
            for (int k = 0; k < 2; k++) {
                if (k == 0) {
                    cout << "  KAMU  HP ";
                } else {
                    cout << "   |   LAWAN HP ";
                }
                if (hpAkhir[k] < 10) {
                    cout << "  ";
                } else if (hpAkhir[k] < 100) {
                    cout << " ";
                }
                cout << hpAkhir[k];
            }
            cout << endl;
            cout << endl;
            cout << "   Tekan ENTER untuk lanjut...";
            getline(cin, masukan);

            // ----- Cek apakah pertandingan berakhir -----
            if (hpPemain <= 0) {
                lanjut = false;
            } else if (hpLawan <= 0) {
                lanjut = false;
            }

            ronde++;
        }

        // ===== LAYAR AKHIR =====
        for (int i = 0; i < 30; i++) {
            cout << endl;
        }

        string teks;
        if (hpPemain > 0) {
            teks = "*  KAMU MENANG!  *";
        } else if (hpLawan > 0) {
            teks = "X  KAMU KALAH!  X";
        } else {
            teks = "=  SERI!  =";
        }

        cout << garisGanda << endl;
        cout << "    PERTANDINGAN SELESAI" << endl;
        cout << "    " << teks << endl;
        cout << garisGanda << endl;
        cout << "    Total ronde : " << ronde - 1 << endl;
        cout << "    HP kamu     : " << hpPemain << "    HP lawan : " << hpLawan << endl;
        cout << garisGanda << endl;
        cout << endl;

        cout << "  Mau tanding ulang lagi? (y/n): ";
        getline(cin, mainLagi);

        if (mainLagi == "y") {
            lagi = true;
        } else if (mainLagi == "Y") {
            lagi = true;
        } else {
            lagi = false;
        }

    } while (lagi == true);

    cout << endl << "  Terima kasih sudah bermain!" << endl << endl;
    return 0;
}

