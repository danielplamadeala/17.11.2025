#include <iostream>
#include <cstring>
#include <algorithm>
using namespace std;

struct Data {
    int zi, luna, an;
};

struct Persoana {
    char nume[50];
    Data d;
};

// compara datele – 1 dacă A este mai veche (pers. mai bătrână)
bool mai_mare(Data a, Data b) {
    if (a.an != b.an) return a.an < b.an;
    if (a.luna != b.luna) return a.luna < b.luna;
    return a.zi < b.zi;
}

int main() {
    int n;
    cout << "Introdu numarul de persoane: ";
    cin >> n;

    Persoana v[50];

    for (int i = 0; i < n; i++) {
        cout << "Nume: ";
        cin >> v[i].nume;
        cout << "Data nasterii (zi luna an): ";
        cin >> v[i].d.zi >> v[i].d.luna >> v[i].d.an;
    }

    int z, l, a, v_an;
    cout << "\nIntrodu ziua cautata: "; cin >> z;
    cout << "Introdu luna cautata: "; cin >> l;
    cout << "Introdu anul cautat: "; cin >> a;
    cout << "Introdu varsta minima v: "; cin >> v_an;

    // a
    cout << "\n=== a) Persoane nascute in ziua " << z << "\n";
    for (int i = 0; i < n; i++)
        if (v[i].d.zi == z) cout << v[i].nume << "\n";

    // b
    cout << "\n=== b) Persoane nascute in luna " << l << "\n";
    for (int i = 0; i < n; i++)
        if (v[i].d.luna == l) cout << v[i].nume << "\n";

    // c
    cout << "\n=== c) Persoane nascute in anul " << a << "\n";
    for (int i = 0; i < n; i++)
        if (v[i].d.an == a) cout << v[i].nume << "\n";

    // d
    cout << "\n=== d) Persoane nascute pe data " << z << "." << l << "." << a << "\n";
    for (int i = 0; i < n; i++)
        if (v[i].d.zi == z && v[i].d.luna == l && v[i].d.an == a)
            cout << v[i].nume << "\n";

    // e & f: gasim min și max după dată
    int idxMax = 0, idxMin = 0;
    for (int i = 1; i < n; i++) {
        if (mai_mare(v[i].d, v[idxMax].d)) idxMax = i;   // mai veche → mai bătrână
        if (mai_mare(v[idxMin].d, v[i].d)) idxMin = i;   // mai nouă → mai tânără
    }

    cout << "\n=== e) Persoana cea mai in varsta ===\n";
    cout << v[idxMax].nume << " (" << v[idxMax].d.zi << "." << v[idxMax].d.luna
         << "." << v[idxMax].d.an << ")\n";

    cout << "\n=== f) Persoana cea mai tanara ===\n";
    cout << v[idxMin].nume << " (" << v[idxMin].d.zi << "." << v[idxMin].d.luna
         << "." << v[idxMin].d.an << ")\n";

    // g) varsta fiecaruia (presupunem anul 2025)
    cout << "\n=== g) Varsta fiecarei persoane ===\n";
    for (int i = 0; i < n; i++) {
        int varsta = 2025 - v[i].d.an;
        cout << v[i].nume << " – " << varsta << " ani\n";
    }

    // h) persoane cu vârsta > v_an
    cout << "\n=== h) Persoane cu varsta mai mare de " << v_an << " ani ===\n";
    for (int i = 0; i < n; i++) {
        int varsta = 2025 - v[i].d.an;
        if (varsta > v_an) cout << v[i].nume << "\n";
    }

    // i) lista în ordine alfabetică — folosim selection sort
    cout << "\n=== i) Lista in ordine alfabetica ===\n";
    for (int i = 0; i < n - 1; i++)
        for (int j = i + 1; j < n; j++)
            if (strcmp(v[i].nume, v[j].nume) > 0)
                swap(v[i], v[j]);

    for (int i = 0; i < n; i++)
        cout << v[i].nume << "\n";

    // j) ordonare dupa data nasterii
    cout << "\n=== j) Lista ordonata dupa data nasterii ===\n";

    // sortam din nou, dupa data
    for (int i = 0; i < n - 1; i++)
        for (int j = i + 1; j < n; j++)
            if (!mai_mare(v[i].d, v[j].d))
                swap(v[i], v[j]);

    for (int i = 0; i < n; i++)
        cout << v[i].nume << " (" << v[i].d.zi << "." << v[i].d.luna
             << "." << v[i].d.an << ")\n";

    // k) persoane de aceeași vârstă (născute în același an)
    cout << "\n=== k) Persoane cu aceeasi varsta (acelasi an) ===\n";

    int vizitat[50] = {0};

    for (int i = 0; i < n; i++) {
        if (!vizitat[i]) {
            cout << "Anul " << v[i].d.an << ": " << v[i].nume;
            vizitat[i] = 1;

            for (int j = i + 1; j < n; j++) {
                if (v[j].d.an == v[i].d.an) {
                    cout << ", " << v[j].nume;
                    vizitat[j] = 1;
                }
            }
            cout << "\n";
        }
    }

    return 0;
}
