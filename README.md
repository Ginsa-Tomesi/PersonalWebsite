<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ginsa Tomesi — Profil & Portofolio</title>
    <style>
        :root {
            --bg: #f8fafc;
            --surface: #ffffff;
            --text: #0f172a;
            --muted: #475569;
            --accent: #2563eb;
            --accent-soft: #eff6ff;
            --border: #e2e8f0;
        }

        @media (prefers-color-scheme: dark) {
            :root {
                --bg: #0b1120;
                --surface: #111827;
                --text: #f1f5f9;
                --muted: #94a3b8;
                --accent: #60a5fa;
                --accent-soft: #1e293b;
                --border: #1e293b;
            }
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.65;
            padding: 2rem 1.25rem;
        }

        .container {
            max-width: 760px;
            margin: 0 auto;
        }

        /* Header / Profil Utama */
        header {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 2.25rem;
            margin-bottom: 1.5rem;
            display: flex;
            flex-wrap: wrap;
            gap: 1.75rem;
            align-items: center;
        }

        .avatar {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            background: var(--accent);
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.25rem;
            font-weight: 700;
            letter-spacing: 1px;
            flex-shrink: 0;
            object-fit: cover;
        }

        .hero-info {
            flex: 1;
            min-width: 240px;
        }

        h1 {
            font-size: 1.85rem;
            line-height: 1.2;
            margin-bottom: 0.35rem;
        }

        .subtitle {
            color: var(--accent);
            font-weight: 600;
            font-size: 0.98rem;
            margin-bottom: 0.75rem;
        }

        .bio {
            color: var(--muted);
            font-size: 0.95rem;
            margin-bottom: 1.25rem;
        }

        .links {
            display: flex;
            flex-wrap: wrap;
            gap: 0.65rem;
        }

        .btn {
            display: inline-block;
            text-decoration: none;
            font-size: 0.875rem;
            font-weight: 600;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            color: var(--text);
            background: var(--bg);
        }

        .btn-primary {
            background: var(--accent);
            color: #ffffff;
            border-color: var(--accent);
        }

        /* Section */
        section {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 1.75rem 2.25rem;
            margin-bottom: 1.5rem;
        }

        h2 {
            font-size: 1.15rem;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 1px solid var(--border);
        }

        /* Keahlian */
        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .tag {
            background: var(--accent-soft);
            color: var(--accent);
            font-size: 0.85rem;
            font-weight: 600;
            padding: 0.35rem 0.85rem;
            border-radius: 999px;
        }

        /* Proyek / Pengalaman */
        .item-list {
            display: grid;
            gap: 1.25rem;
        }

        .item {
            padding-bottom: 1.25rem;
            border-bottom: 1px solid var(--border);
        }

        .item:last-child {
            padding-bottom: 0;
            border-bottom: none;
        }

        .item-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-bottom: 0.3rem;
        }

        .item-title {
            font-weight: 700;
            font-size: 1rem;
        }

        .item-meta {
            font-size: 0.82rem;
            color: var(--muted);
        }

        .item p {
            color: var(--muted);
            font-size: 0.92rem;
        }

        .item a {
            color: var(--accent);
            text-decoration: none;
            font-size: 0.875rem;
            font-weight: 600;
            display: inline-block;
            margin-top: 0.4rem;
        }

        /* Footer */
        footer {
            text-align: center;
            color: var(--muted);
            font-size: 0.85rem;
            padding: 1rem 0 2rem;
        }

        @media (max-width: 540px) {
            header, section {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Profil Utama -->
        <header>
            <!-- Jika ingin memakai foto asli, ganti div .avatar di bawah dengan tag <img src="foto.jpg" alt="Ginsa Tomesi" class="avatar"> -->
            <div class="avatar" aria-label="Inisial GT">GT</div>
            
            <div class="hero-info">
                <h1>Ginsa Tomesi</h1>
                <div class="subtitle">Informatics Graduate • Certified Hacking Forensic Investigator (CHFI)</div>
                <p class="bio">
                    Profesional berlatar belakang Teknik Informatika dengan minat pada keamanan siber, forensik digital, arsitektur jaringan, serta analisis sistem informasi.
                </p>
                <div class="links">
                    <a href="https://github.com/username-github" target="_blank" rel="noopener" class="btn btn-primary">GitHub</a>
                    <a href="https://linkedin.com/in/username-linkedin" target="_blank" rel="noopener" class="btn">LinkedIn</a>
                    <a href="mailto:email@domain.com" class="btn">Email</a>
                </div>
            </div>
        </header>

        <!-- Tentang -->
        <section>
            <h2>Tentang</h2>
            <p class="bio" style="margin-bottom: 0;">
                Lulusan Sarjana Informatika dari Universitas Sanata Dharma, Yogyakarta, serta pemegang sertifikasi profesional <strong>Computer Hacking Forensic Investigator (CHFI)</strong> dari EC-Council. Berpengalaman dalam analisis jaringan TCP/IP, investigasi forensik digital, tata kelola sistem, dan pengembangan solusi berbasis teknologi.
            </p>
        </section>

        <!-- Keahlian -->
        <section>
            <h2>Keahlian & Fokus</h2>
            <div class="tags">
                <span class="tag">Digital Forensics (CHFI)</span>
                <span class="tag">Network Architecture (TCP/IP, OSPF, VLSM)</span>
                <span class="tag">Packet Analysis (Wireshark)</span>
                <span class="tag">Cybersecurity</span>
                <span class="tag">HTML & CSS</span>
                <span class="tag">System & Risk Analysis</span>
            </div>
        </section>

        <!-- Pendidikan & Sertifikasi -->
        <section>
            <h2>Pendidikan & Sertifikasi</h2>
            <div class="item-list">
                <div class="item">
                    <div class="item-header">
                        <span class="item-title">Computer Hacking Forensic Investigator (CHFI)</span>
                        <span class="item-meta">EC-Council</span>
                    </div>
                    <p>Sertifikasi profesional di bidang investigasi forensik digital, akuisisi barang bukti elektronik, dan analisis insiden siber.</p>
                </div>
                <div class="item">
                    <div class="item-header">
                        <span class="item-title">S1 Teknik Informatika</span>
                        <span class="item-meta">Universitas Sanata Dharma, Yogyakarta</span>
                    </div>
                    <p>Fokus pada rekayasa perangkat lunak, jaringan komputer, dan keamanan informasi.</p>
                </div>
            </div>
        </section>

        <!-- Proyek / Repositori -->
        <section>
            <h2>Proyek & Repositori</h2>
            <div class="item-list">
                <div class="item">
                    <div class="item-header">
                        <span class="item-title">Network Packet & OS Fingerprinting Lab</span>
                        <span class="item-meta">Wireshark • TCP/IP</span>
                    </div>
                    <p>Dokumentasi analisis lalu lintas jaringan, identifikasi sistem operasi pasif, dan simulasi routing.</p>
                    <a href="https://github.com/username-github/nama-repo-1" target="_blank" rel="noopener">Lihat Repositori &rarr;</a>
                </div>
                <div class="item">
                    <div class="item-header">
                        <span class="item-title">Digital Forensics Checklist & Notes</span>
                        <span class="item-meta">Markdown • Security</span>
                    </div>
                    <p>Catatan teknis standar prosedur penanganan barang bukti digital dan analisis log sistem.</p>
                    <a href="https://github.com/username-github/nama-repo-2" target="_blank" rel="noopener">Lihat Repositori &rarr;</a>
                </div>
            </div>
        </section>

        <footer>
            &copy; 2026 Ginsa Tomesi. Dihosting secara statis di GitHub Pages.
        </footer>
    </div>

</body>
</html>
