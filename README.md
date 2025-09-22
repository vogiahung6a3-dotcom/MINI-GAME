# MINI-GAME
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    srand(time(0)); // tạo seed cho random

    int secret = rand() % 100 + 1; // số bí mật từ 1 đến 100
    int guess = 0, attempts = 0;

    cout << "=============================\n";
    cout << "    TRO CHOI DOAN SO\n";
    cout << "=============================\n";
    cout << "May da chon mot so tu 1 den 100.\n";
    cout << "Hay doan xem do la so nao!\n\n";

    while (guess != secret) {
        cout << "Nhap so ban doan: ";
        cin >> guess;
        attempts++;

        if (guess > secret) {
            cout << "Qua lon! Thu lai.\n";
        } else if (guess < secret) {
            cout << "Qua nho! Thu lai.\n";
        } else {
            cout << "\n🎉 Chinh xac! So bi mat la " << secret << ".\n";
            cout << "Ban da doan dung sau " << attempts << " lan.\n";
        }
    }

    cout << "\nCam on ban da choi game!\n";
    return 0;
}
g++ -std=c++17 game.cpp -o game
./game
