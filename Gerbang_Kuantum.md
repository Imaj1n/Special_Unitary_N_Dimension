
Kita nyatakan matriks uniter $U \in U(4)$ dalam basis komputasi $\{\vert{}00\rangle, \vert{}01\rangle, \vert{}10\rangle, \vert{}11\rangle\}$ sebagai matriks kompleks $4 \times 4$:

  

$$U = \begin{pmatrix} u_{11} & u_{12} & u_{13} & u_{14} \\ u_{21} & u_{22} & u_{23} & u_{24} \\ u_{31} & u_{32} & u_{33} & u_{34} \\ u_{41} & u_{42} & u_{43} & u_{44} \end{pmatrix}$$

Vektor keadaan awal $\vert{}00\rangle$ dan keadaan Bell tujuan $\vert{}\Psi^+\rangle = \frac{1}{\sqrt{2}}(\vert{}01\rangle + \vert{}10\rangle)$ masing-masing direpresentasikan sebagai vektor kolom:

  

$$\vert{}00\rangle = \begin{pmatrix} 1 \\ 0 \\ 0 \\ 0 \end{pmatrix}, \qquad \vert{}\Psi^+\rangle = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ 1 \\ 0 \end{pmatrix}$$

**1. Operasi Perkalian Matriks**

Mengalikan $U$ dengan $\vert{}00\rangle$ akan menyeleksi kolom pertama dari matriks $U$:

  

$$U \vert{}00\rangle = \begin{pmatrix} u_{11} & u_{12} & u_{13} & u_{14} \\ u_{21} & u_{22} & u_{23} & u_{24} \\ u_{31} & u_{32} & u_{33} & u_{34} \\ u_{41} & u_{42} & u_{43} & u_{44} \end{pmatrix} \begin{pmatrix} 1 \\ 0 \\ 0 \\ 0 \end{pmatrix} = \begin{pmatrix} u_{11} \\ u_{21} \\ u_{31} \\ u_{41} \end{pmatrix}$$

Menyamakan hasilnya dengan $\vert{}\Psi^+\rangle$ memberikan nilai eksak untuk keempat elemen di kolom pertama:

  

$$\begin{pmatrix} u_{11} \\ u_{21} \\ u_{31} \\ u_{41} \end{pmatrix} = \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \\ 0 \end{pmatrix} \implies \begin{cases} u_{11} = 0 \\ u_{21} = \frac{1}{\sqrt{2}} \\ u_{31} = \frac{1}{\sqrt{2}} \\ u_{41} = 0 \end{cases}$$

**2. Syarat Uniter ($U^\dagger U = I_4$)**

Agar $U$ merupakan matriks uniter yang sah, keempat vektor kolomnya ($\vec{c}_1, \vec{c}_2, \vec{c}_3, \vec{c}_4$) harus saling ortonormal ($\vec{c}_i^\dagger \vec{c}_j = \delta_{ij}$):

  

-   **Normalisasi kolom pertama ($\vec{c}_1^\dagger \vec{c}_1 = 1$):**
    
    $$\vert{}0\vert{}^2 + \left\vert{}\frac{1}{\sqrt{2}}\right\vert{}^2 + \left\vert{}\frac{1}{\sqrt{2}}\right\vert{}^2 + \vert{}0\vert{}^2 = \frac{1}{2} + \frac{1}{2} = 1 \quad (\text{terpenuhi otomatis})$$
    
-   **Ortogonalitas terhadap kolom ke-$j$ ($\vec{c}_1^\dagger \vec{c}_j = 0$ untuk $j = 2, 3, 4$):**
    
    $$0 \cdot u_{1j} + \frac{1}{\sqrt{2}} u_{2j} + \frac{1}{\sqrt{2}} u_{3j} + 0 \cdot u_{4j} = 0 \implies u_{3j} = -u_{2j}$$
    
-   **Normalisasi dan ortogonalitas antar kolom $j, k \in \{2, 3, 4\}$ ($\vec{c}_j^\dagger \vec{c}_k = \delta_{jk}$):** Dengan mensubstitusikan $u_{3j} = -u_{2j}$, syarat hasil kali dalam antar kolom sisa menjadi:
    
    $$u_{1j}^* u_{1k} + 2 u_{2j}^* u_{2k} + u_{4j}^* u_{4k} = \delta_{jk}$$
    

**3. Bentuk Umum Matriks $U$**

Untuk menyederhanakan sistem persamaan di atas, definisikan matriks kompleks $3 \times 3$ bernama $V$ dengan elemen $v_{ab}$ ($a,b \in \{1,2,3\}$) sedemikian rupa sehingga untuk setiap kolom $j \in \{2, 3, 4\}$ (dengan indeks $b = j - 1$):

  

$$u_{1j} = v_{1b}, \qquad u_{2j} = \frac{1}{\sqrt{2}} v_{2b}, \qquad u_{3j} = -\frac{1}{\sqrt{2}} v_{2b}, \qquad u_{4j} = v_{3b}$$

Jika disubstitusikan kembali ke syarat ortonormalitas kolom, persamaan di atas tereduksi menjadi syarat uniter standar $3 \times 3$:

  

$$v_{1b}^* v_{1c} + v_{2b}^* v_{2c} + v_{3b}^* v_{3c} = \delta_{bc} \iff V^\dagger V = I_3$$

Dengan demikian, seluruh matriks $U$ yang menghubungkan $\vert{}00\rangle$ ke $\vert{}\Psi^+\rangle$ memiliki bentuk eksplisit:

  

$$U = \begin{pmatrix} 0 & v_{11} & v_{12} & v_{13} \\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} v_{21} & \frac{1}{\sqrt{2}} v_{22} & \frac{1}{\sqrt{2}} v_{23} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} v_{21} & -\frac{1}{\sqrt{2}} v_{22} & -\frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix}$$

Bisa. Matriks $U$ tersebut dapat difaktorkan menjadi perkalian **3 matriks** secara persis:

  

$$U = P \cdot R \cdot \tilde{V}$$

dengan masing-masing faktor matriks $4 \times 4$ didefinisikan sebagai berikut:

  

$$U = \underbrace{\begin{pmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}}_{P \text{ (Permutasi)}} \underbrace{\begin{pmatrix} \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} & 0 \\ 0 & 1 & 0 & 0 \\ \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}}_{R \text{ (Rotasi / Hadamard)}} \underbrace{\begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & v_{11} & v_{12} & v_{13} \\ 0 & v_{21} & v_{22} & v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix}}_{\tilde{V} = 1 \oplus V}$$

**Bukti Perkalian Langkah demi Langkah**

  

1.  **Perkalian $R \cdot \tilde{V}$ (Menggabungkan rotasi dengan kebebasan uniter $3 \times 3$):**
    
    $$R \cdot \tilde{V} = \begin{pmatrix} \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} & 0 \\ 0 & 1 & 0 & 0 \\ \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & v_{11} & v_{12} & v_{13} \\ 0 & v_{21} & v_{22} & v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix} = \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} v_{21} & \frac{1}{\sqrt{2}} v_{22} & \frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{11} & v_{12} & v_{13} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} v_{21} & -\frac{1}{\sqrt{2}} v_{22} & -\frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix}$$
    
2.  **Kalikan dengan $P$ dari kiri (Menukar baris ke-1 dan baris ke-2):**
    
    $$P \cdot (R \cdot \tilde{V}) = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} v_{21} & \frac{1}{\sqrt{2}} v_{22} & \frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{11} & v_{12} & v_{13} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} v_{21} & -\frac{1}{\sqrt{2}} v_{22} & -\frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix} = \begin{pmatrix} 0 & v_{11} & v_{12} & v_{13} \\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} v_{21} & \frac{1}{\sqrt{2}} v_{22} & \frac{1}{\sqrt{2}} v_{23} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} v_{21} & -\frac{1}{\sqrt{2}} v_{22} & -\frac{1}{\sqrt{2}} v_{23} \\ 0 & v_{31} & v_{32} & v_{33} \end{pmatrix}$$
    

**Makna Fisik Tiap Matriks**

  

-   **$\tilde{V} = 1 \oplus V$:** Membiarkan keadaan $\vert{}00\rangle$ tidak berubah ($\tilde{V}\vert{}00\rangle = \vert{}00\rangle$), sementara memutar subruang $\{\vert{}01\rangle, \vert{}10\rangle, \vert{}11\rangle\}$ secara sembarang menggunakan matriks uniter $V \in U(3)$.
    
-   **$R = H \otimes I$:** Menerapkan gerbang Hadamard pada qubit pertama, mengubah $\vert{}00\rangle \mapsto \frac{1}{\sqrt{2}}(\vert{}00\rangle + \vert{}10\rangle)$.
    
-   **$P = \text{CNOT}_{12}$:** Menerapkan gerbang CNOT dengan qubit pertama sebagai kontrol, membalik bit kedua saat bit pertama bernilai $1$ sehingga $\frac{1}{\sqrt{2}}(\vert{}00\rangle + \vert{}10\rangle) \mapsto \frac{1}{\sqrt{2}}(\vert{}01\rangle + \vert{}10\rangle) = \vert{}\Psi^+\rangle$ (Catatan: matriks $P$ di atas adalah $\text{CNOT}_{12}$ yang dibalik basisnya pada blok atas, atau setara dengan $\text{CNOT}_{12}(I \otimes X)$).
    

Jika faktor $P \cdot R$ digabung menjadi satu matriks gerbang tetap $U_0 = \text{CNOT}_{12}(H \otimes X)$, dekomposisinya langsung menyusut menjadi bentuk kanonik _coset_:

$$U = \underbrace{\text{CNOT}_{12}(H \otimes X)}_{U_0} \cdot \underbrace{(1 \oplus V)}_{\text{Stabilisator } U(3)}$$[gambar sirkuit1.png] (bagian ini harus diperbaiki)

dalam bentuk lain bisa ditulis dalam 

$$U = \text{CNOT}_{12} \, (HZ \otimes I) \, \tilde{V}$$  [gambar sirkuit2.png]

kemudian dengan kemungkinan lain dapat dibangun dari gerbang rotasi Ising $XX$ adalah:


$$R_{xx}(\theta) = \exp\left(-i\frac{\theta}{2} X \otimes X\right) = \cos\left(\frac{\theta}{2}\right)(I \otimes I) - i\sin\left(\frac{\theta}{2}\right)(X \otimes X)$$

Jika kamu memasukkan sudut **$\theta = \frac{\pi}{2}$**, matriks $4 \times 4$-nya menjadi:

  

$$R_{xx}\left(\frac{\pi}{2}\right) = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 0 & 0 & -i \\ 0 & 1 & -i & 0 \\ 0 & -i & 1 & 0 \\ -i & 0 & 0 & 1 \end{pmatrix}$$

Ketika dikalikan dengan $\vert{}00\rangle$ (kolom pertama):

  

$$R_{xx}\left(\frac{\pi}{2}\right) \vert{}00\rangle = \frac{1}{\sqrt{2}}\left(\vert{}00\rangle - i\vert{}11\rangle\right)$$

 Tinggal tambahkan satu gerbang fasa 1-qubit **$S = \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}$** pada salah satu qubit setelahnya:

  

$$(I \otimes S) \, R_{xx}\left(\frac{\pi}{2}\right) \vert{}00\rangle = \frac{1}{\sqrt{2}}\left(\vert{}00\rangle + \vert{}11\rangle\right)$$ [gambar sirkuit3.png]


