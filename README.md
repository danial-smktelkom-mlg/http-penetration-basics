---


---

<h1 id="📝-http-penetration-basics">📝 HTTP Penetration Basics</h1>
<p><strong>Mata Pelajaran</strong> : Teknik Komputer dan Jaringan<br>
<strong>Kelas/Semester</strong> : XI / Ganjil<br>
<strong>Topik</strong> : HTTP dan Struktur Web<br>
<strong>Judul Proyek</strong> : HTTP Security Test</p>
<hr>
<h2 id="🎯-tujuan-pembelajaran">🎯 Tujuan Pembelajaran</h2>
<p>Setelah menyelesaikan jobsheet ini, kamu akan bisa:</p>
<ol>
<li>
<p>Mengamati bagaimana <strong>request–response</strong> HTTP terjadi.</p>
</li>
<li>
<p>Melihat risiko keamanan jika data dikirim lewat <strong>HTTP biasa</strong>.</p>
</li>
<li>
<p>Mengetahui cara memanipulasi request (header, cookie, session).</p>
</li>
<li>
<p>Membandingkan perbedaan <strong>HTTP</strong> dan <strong>HTTPS</strong>.</p>
</li>
</ol>
<p>📌 Anggaplah kamu sebagai <strong>tester keamanan</strong> yang ingin memeriksa apakah sebuah website sudah cukup aman atau masih berbahaya.</p>
<hr>
<h2 id="⏱️-alokasi-waktu">⏱️ Alokasi Waktu</h2>
<p>1 × Pertemuan (3 × 45 menit).</p>
<hr>
<h2 id="🛠️-alat-dan-bahan">🛠️ Alat dan Bahan</h2>
<ul>
<li>
<p>Laptop/PC dengan <strong>Kali Linux</strong></p>
</li>
<li>
<p><strong>Browser Firefox ESR</strong></p>
</li>
<li>
<p><strong>Terminal</strong> (bash/zsh)</p>
</li>
<li>
<p>Tools: <code>curl</code>, <code>curl -v</code>, <code>curl -I</code>, <code>curl -H</code></p>
</li>
<li>
<p>Target Website:</p>
<ul>
<li>
<p><code>http://testphp.vulnweb.com/</code> (demo site Acunetix)</p>
</li>
<li>
<p><code>http://httpbin.org/</code> &amp; <code>https://httpbin.org/</code> (perbandingan HTTP vs HTTPS)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2 id="🔧-langkah-kerja">🔧 Langkah Kerja</h2>
<h3 id="information-gathering-–-mengenali-server">1. Information Gathering – Mengenali Server</h3>
<p>💻 Perintah:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -I http://testphp.vulnweb.com/

</code></pre>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Perhatikan <strong>Status Code</strong>, <strong>Server</strong>, <strong>Content-Type</strong>.</p>
</li>
<li>
<p>Kalau server menampilkan detail seperti <code>nginx</code> atau <code>PHP</code>, artinya informasi ini bisa dipakai attacker untuk mencari kelemahan.</p>
</li>
</ul>
<p>📌 <em>Ingat: server yang baik biasanya menyembunyikan detail teknis supaya tidak jadi celah.</em></p>
<hr>
<h3 id="login-request-analysis-–-mengamati-pengiriman-kredensial">2. Login Request Analysis – Mengamati Pengiriman Kredensial</h3>
<p>💻 Perintah di browser:</p>
<ol>
<li>
<p>Buka <code>http://testphp.vulnweb.com/login.php</code>.</p>
</li>
<li>
<p>Aktifkan <strong>Developer Tools → Network (Ctrl+Shift+E)</strong>.</p>
</li>
<li>
<p>Login pakai data dummy <code>uname=test</code> &amp; <code>pass=test</code>.</p>
</li>
</ol>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Lihat tab <strong>Network</strong>.</p>
</li>
<li>
<p>Kamu akan melihat body request <code>uname=test&amp;pass=test</code>.</p>
</li>
<li>
<p>Karena pakai <strong>HTTP</strong>, data username dan password terkirim <strong>terang-terangan</strong>!</p>
</li>
</ul>
<p>📌 <em>Kalau kamu lihat password muncul jelas, artinya website tidak aman.</em></p>
<p>💻 Perintah di terminal:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -v -X POST http://testphp.vulnweb.com/userinfo.php \
-d <span class="token string">"uname=test&amp;pass=test"</span>

</code></pre>
<hr>
<h3 id="request-manipulation-–-mengubah-header">3. Request Manipulation – Mengubah Header</h3>
<p>💻 Perintah:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -A <span class="token string">"FakeBrowser/1.0"</span> -X POST http://testphp.vulnweb.com/userinfo.php \
-d <span class="token string">"uname=test&amp;pass=test"</span>

</code></pre>
<pre class=" language-bash"><code class="prism  language-bash">curl -e <span class="token string">"http://malicious-site.com"</span> -X POST http://testphp.vulnweb.com/userinfo.php \
-d <span class="token string">"uname=test&amp;pass=test"</span>

</code></pre>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Cek apakah server tetap menerima request.</p>
</li>
<li>
<p>Biasanya server tidak peduli User-Agent atau Referer.</p>
</li>
</ul>
<p>📌 <em>Kalau header User-Agent diubah tapi tetap diterima, artinya server tidak peduli identitas browser.</em></p>
<hr>
<h3 id="cookie--session-handling">4. Cookie &amp; Session Handling</h3>
<p>💻 Perintah di browser:</p>
<ul>
<li>
<p>Login, lalu buka <strong>Storage → Cookies</strong> di Developer Tools.</p>
</li>
<li>
<p>Catat nama cookie, value, dan apakah ada atribut <code>Secure</code> atau <code>HttpOnly</code>.</p>
</li>
</ul>
<p>💻 Perintah di terminal:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -c cookie.txt http://testphp.vulnweb.com/login.php
curl -b cookie.txt http://testphp.vulnweb.com/userinfo.php

</code></pre>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Kamu akan lihat server tetap menolak akses (“you must login”).</p>
</li>
<li>
<p>Artinya sekadar menyimpan cookie dari login page belum membuat session valid.</p>
</li>
</ul>
<p>📌 <em>Session valid biasanya baru diberikan setelah login berhasil lewat POST request.</em></p>
<hr>
<h3 id="replay--parameter-tampering">5. Replay &amp; Parameter Tampering</h3>
<p>💻 Perintah:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -X POST http://testphp.vulnweb.com/userinfo.php \
-d <span class="token string">"uname=admin&amp;pass=admin"</span>

</code></pre>
<pre class=" language-bash"><code class="prism  language-bash">curl <span class="token string">"http://testphp.vulnweb.com/userinfo.php?uname=test&amp;debug=true"</span>

</code></pre>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Server tetap menolak (tidak muncul pesan error internal).</p>
</li>
<li>
<p>Namun, cara ini sering dipakai attacker untuk brute force atau menguji parameter tersembunyi.</p>
</li>
</ul>
<p>📌 <em>Meski gagal, percobaan ini memperlihatkan metode tampering yang nyata di dunia keamanan.</em></p>
<hr>
<h3 id="perbandingan-http-vs-https">6. Perbandingan HTTP vs HTTPS</h3>
<p>💻 Perintah:</p>
<pre class=" language-bash"><code class="prism  language-bash">curl -v -X POST http://httpbin.org/post -d <span class="token string">"uname=test&amp;pass=test"</span>

</code></pre>
<pre class=" language-bash"><code class="prism  language-bash">curl -v -X POST https://httpbin.org/post -d <span class="token string">"uname=test&amp;pass=test"</span>

</code></pre>
<p>👀 Pengamatan:</p>
<ul>
<li>
<p>Pada HTTP → data dikirim plaintext.</p>
</li>
<li>
<p>Pada HTTPS → data tetap terlihat di sisi aplikasi, tapi di jaringan sudah terenkripsi.</p>
</li>
</ul>
<p>📌 <em>HTTPS melindungi data dari penyadapan di jaringan.</em></p>
<hr>
<h2 id="📊-hasil-laporan-yang-diharapkan">📊 Hasil Laporan yang Diharapkan</h2>
<ol>
<li>
<p><strong>Tabel Information Gathering</strong> (Status Code, Server, Header penting).</p>
</li>
<li>
<p><strong>Screenshot Login Request di DevTools</strong> (tab <em>Network</em>).</p>
</li>
<li>
<p><strong>Hasil curl -v Request Login</strong> (dengan body terlihat).</p>
</li>
<li>
<p><strong>Percobaan Manipulasi Header</strong> dan hasil respon server.</p>
</li>
<li>
<p><strong>Analisis Cookie</strong> (nama, value, atribut keamanan: Secure/HttpOnly).</p>
</li>
<li>
<p><strong>Simulasi Session Reuse dengan file cookie</strong>.</p>
</li>
<li>
<p><strong>Percobaan Parameter Tampering</strong> dan analisis respon.</p>
</li>
<li>
<p><strong>Perbandingan HTTP vs HTTPS dalam bentuk tabel + kesimpulan 3–4 kalimat.</strong></p>
</li>
</ol>
<hr>
<h2 id="📂-pengumpulan-file">📂 Pengumpulan File</h2>
<p>Siswa mengumpulkan hasil dalam bentuk:</p>
<ul>
<li>
<p><strong>Dokumen Laporan (.docx / .pdf)</strong> berisi tabel, analisis, dan screenshot.</p>
</li>
<li>
<p><strong>File Pendukung</strong>:</p>
<ul>
<li>
<p><code>screenshot-login.png</code> (dari Firefox DevTools)</p>
</li>
<li>
<p><code>curl-output.txt</code> (log hasil curl yang relevan)</p>
</li>
<li>
<p><code>cookie.txt</code> (file cookie hasil simpan curl)</p>
</li>
</ul>
</li>
</ul>
<p>Semua file dikumpulkan dalam satu folder dengan format nama:</p>
<p><code>XI-TKJ_NamaSiswa_HTTP-SecurityTest.zip</code></p>

