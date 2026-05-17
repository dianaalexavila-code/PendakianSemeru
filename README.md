# PendakianSemeru
public class PendakianSemeru {
    public static void main(String[] args) {
        int tenaga = 12;
        String jalur = "LLLLLUUULRLDDLDRUULLLUUU";

        cekPendakian(tenaga, jalur);
    }

    static void cekPendakian(int tenaga, String jalur) {
        // Representasi peta jalur (array 2D)
        char[][] peta = {
            // isi array sesuai peta jalur hijau dan blank
        };

        int x = 0, y = 0; // posisi awal di P1
        for (char langkah : jalur.toCharArray()) {
            switch (langkah) {
                case 'L': x--; tenaga--; break;
                case 'R': x++; tenaga--; break;
                case 'U': y--; tenaga--; break;
                case 'D': y++; tenaga--; break;
                case 'r':
                    if (diPos(x,y)) tenaga += 10;
                    else {
                        System.out.println("Mohon maaf, istirahat hanya diperbolehkan di Pos -pos yang tersedia");
                        return;
                    }
                    break;
            }

            if (!jalurValid(peta, x, y)) {
                System.out.println("Jalur anda salah, anda masuk ke jurang/blank");
                return;
            }
        }

        if (tenaga > 0 && diPuncak(x,y)) {
            System.out.println("Selamat, anda berhasil mencapai Puncak Mahameru, sisa tenaga: " + tenaga);
        } else {
            System.out.println("Jalur benar, tapi tenaga tidak cukup");
        }
    }

    static boolean jalurValid(char[][] peta, int x, int y) {
        // cek apakah posisi masih di jalur hijau
        return true; // logika disesuaikan
    }

    static boolean diPos(int x, int y) {
        // cek apakah posisi adalah pos resmi
        return true; // logika disesuaikan
    }

    static boolean diPuncak(int x, int y) {
        // cek apakah posisi adalah Puncak Mahameru
        return true; // logika disesuaikan
    }
}
