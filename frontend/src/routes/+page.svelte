<script lang="ts">
  import { goto } from '$app/navigation';
  import PublicShell from '#lib/components/PublicShell.svelte';
  import Icon from '#lib/components/Icon.svelte';
  import { landingScroll } from '$lib/motion';

  const sources = [
    { icon: 'sanitation', name: 'Sanitasi dasar', unit: 'Persentase sekolah', slug: 'persentase-sekolah-dengan-akses-terhadap-fasilitas-sanitasi-dasar-2025-indonesia' },
    { icon: 'water', name: 'Air minum layak', unit: 'Persentase sekolah', slug: 'persentase-sekolah-dengan-akses-terhadap-air-minum-layak-2025' },
    { icon: 'internet', name: 'Internet pengajaran', unit: 'Jumlah sekolah', slug: 'jumlah-sekolah-dengan-akses-internet-untuk-pengajaran-2025-2' },
    { icon: 'computer', name: 'Komputer pengajaran', unit: 'Jumlah sekolah', slug: 'jumlah-sekolah-dengan-akses-komputer-untuk-pengajaran-2025-2' }
  ] as const;

  const provinces = [
    ['11', 'Aceh'],
    ['12', 'Sumatera Utara'],
    ['13', 'Sumatera Barat'],
    ['14', 'Riau'],
    ['15', 'Jambi'],
    ['16', 'Sumatera Selatan'],
    ['17', 'Bengkulu'],
    ['18', 'Lampung'],
    ['19', 'Kep. Bangka Belitung'],
    ['21', 'Kepulauan Riau'],
    ['31', 'DKI Jakarta'],
    ['32', 'Jawa Barat'],
    ['33', 'Jawa Tengah'],
    ['34', 'DI Yogyakarta'],
    ['35', 'Jawa Timur'],
    ['36', 'Banten'],
    ['51', 'Bali'],
    ['52', 'Nusa Tenggara Barat'],
    ['53', 'Nusa Tenggara Timur'],
    ['61', 'Kalimantan Barat'],
    ['62', 'Kalimantan Tengah'],
    ['63', 'Kalimantan Selatan'],
    ['64', 'Kalimantan Timur'],
    ['65', 'Kalimantan Utara'],
    ['71', 'Sulawesi Utara'],
    ['72', 'Sulawesi Tengah'],
    ['73', 'Sulawesi Selatan'],
    ['74', 'Sulawesi Tenggara'],
    ['75', 'Gorontalo'],
    ['76', 'Sulawesi Barat'],
    ['81', 'Maluku'],
    ['82', 'Maluku Utara'],
    ['91', 'Papua'],
    ['92', 'Papua Barat'],
    ['93', 'Papua Selatan'],
    ['94', 'Papua Tengah'],
    ['95', 'Papua Pegunungan'],
    ['96', 'Papua Barat Daya']
  ] as const;

  const heroMetrics = [
    { value: '38', label: 'Provinsi terpetakan', detail: 'Cakupan nasional SD hingga SLB' },
    { value: '20,6%–92,4%', label: 'Rentang sanitasi dasar SD', detail: 'Papua Pegunungan vs DKI Jakarta' },
    { value: '4', label: 'Indikator inti terbuka', detail: 'Sanitasi, air, internet, komputer' },
    { value: 'CP-SAT', label: 'Solver alokasi & MCDA', detail: 'Simulasi bobot dan anggaran terukur' }
  ] as const;

  const showcaseModes = {
    explorer: {
      id: 'explorer',
      tabLabel: 'Peta GIS 38 Provinsi',
      url: 'equora.id/explore',
      image: '/images/landing/explorer.webp',
      alt: 'Antarmuka Explorer Equora menampilkan peta sebaran sanitasi dasar SD di 38 provinsi Indonesia beserta daftar lima akses terendah.',
      kicker: 'Open Government Data · Peta GIS',
      title: 'Peta tematik dan bukti sumber hingga tingkat sel',
      description: 'Bandingkan kondisi fasilitas sekolah lintas 38 provinsi, kenali wilayah dengan akses terendah, lalu periksa rujukan sel berkas asli dari Kemendikdasmen.',
      highlightsTitle: 'Contoh akses sanitasi dasar SD terendah (2025/2026)',
      highlights: [
        { label: 'Papua Pegunungan', value: '20,62%' },
        { label: 'Maluku Utara', value: '35,59%' },
        { label: 'Sulawesi Barat', value: '37,82%' }
      ],
      ctaLabel: 'Buka Peta GIS Explorer',
      ctaHref: '/explore'
    },
    studio: {
      id: 'studio',
      tabLabel: 'Studio Simulasi CP-SAT',
      url: 'equora.id/studio',
      image: '/images/landing/studio.webp',
      alt: 'Antarmuka Studio Simulasi Equora untuk mengatur plafon anggaran, biaya per paket, dan bobot prioritas empat indikator fasilitas sekolah.',
      kicker: 'Decision Support · Optimasi Alokasi',
      title: 'Uji bobot prioritas dan batasan anggaran secara transparan',
      description: 'Susun bobot kebutuhan MCDA, tentukan plafon anggaran serta kuota per provinsi, lalu jalankan solver CP-SAT untuk melihat alokasi dan mengunduh Memo Kebijakan PDF.',
      highlightsTitle: 'Parameter yang dapat diuji langsung',
      highlights: [
        { label: 'Preset prioritas', value: '4 titik awal siap uji' },
        { label: 'Kendala anggaran', value: 'Plafon, biaya, kuota min/maks' },
        { label: 'Jejak audit', value: 'Snapshot, komparasi & PDF' }
      ],
      ctaLabel: 'Coba Studio Simulasi',
      ctaHref: '/studio'
    }
  } as const;

  type ShowcaseKey = keyof typeof showcaseModes;
  let activeShowcase = $state<ShowcaseKey>('explorer');
  let selectedProvince = $state('');
  const currentShowcase = $derived(showcaseModes[activeShowcase]);

  function openProvince(event: SubmitEvent) {
    event.preventDefault();
    const target = selectedProvince
      ? `/daerah?province=${encodeURIComponent(selectedProvince)}`
      : '/daerah';
    void goto(target);
  }
</script>

<svelte:head>
  <title>Equora | Data pendidikan untuk keputusan yang lebih terarah</title>
  <meta name="description" content="Telusuri fasilitas pendidikan antarprovinsi dengan data terbuka, periksa sumber dan asumsi, lalu uji skenario alokasi anggaran yang dapat dipertanggungjawabkan." />
</svelte:head>

<PublicShell calm>
  <section class="landing-hero eq-container" aria-labelledby="hero-title" use:landingScroll>
    <div class="landing-progress" aria-hidden="true"></div>
    <div class="hero-copy">
      <p class="hero-eyebrow" data-motion="fade">
        <span class="eyebrow-dot" aria-hidden="true"></span>
        Open Government Data · Kemendikdasmen 2025/2026
      </p>
      <h1 id="hero-title" data-motion="blur"><span>Beda wilayah.</span><br />Beda kebutuhan.</h1>
      <p data-motion="fade" data-motion-delay="70">Bagaimana fasilitas sekolah di provinsi Anda?<br class="desktop-break" /> Periksa sanitasi, air, internet, dan komputer lewat data terbuka, lengkap dengan sumber, asumsi, dan simulasi prioritas yang bisa dipertanggungjawabkan.</p>
      <div class="hero-actions" data-motion="pop" data-motion-delay="140">
        <a class="landing-button primary" href="/daerah">Pendidikan di Daerah Saya</a>
        <a class="text-link" href="/explore">Telusuri data pendidikan</a>
      </div>

      <form class="quick-jump" action="/daerah" method="GET" onsubmit={openProvince} data-motion="fade" data-motion-delay="180">
        <label class="eq-sr-only" for="hero-province">Pilih provinsi untuk melihat kondisi fasilitas sekolah</label>
        <div class="quick-jump-field">
          <span class="quick-jump-icon" aria-hidden="true"><Icon name="map" size={18} /></span>
          <select id="hero-province" name="province" bind:value={selectedProvince}>
            <option value="">Pilih provinsi Anda (38 provinsi)</option>
            {#each provinces as [code, name]}
              <option value={code}>{name}</option>
            {/each}
          </select>
        </div>
        <button class="quick-jump-button" type="submit">
          <span>Lihat Profil</span>
          <Icon name="arrow" size={16} />
        </button>
      </form>
    </div>

    <dl class="hero-metrics" aria-label="Ringkasan cakupan data Equora" data-motion="fade" data-motion-delay="190">
      {#each heroMetrics as metric}
        <div class="metric-item">
          <dt>{metric.label}</dt>
          <dd class="metric-value">{metric.value}</dd>
          <dd class="metric-detail">{metric.detail}</dd>
        </div>
      {/each}
    </dl>

    <div id="pratinjau" class="product-preview" data-motion="scale" data-motion-delay="220">
      <figure class="hero-figure">
        <img class="school-illustration" src="/images/landing/school-editorial.webp"
          alt="Ilustrasi sekolah dengan ruang kelas, fasilitas air dan cuci tangan, serta laboratorium komputer."
          width="1738" height="905" fetchpriority="high" />
        <figcaption class="hero-caption">
          <span>Fokus 4 indikator fasilitas sekolah:</span>
          <span class="caption-pills">
            <span><Icon name="sanitation" size={14} /> Sanitasi dasar</span>
            <span><Icon name="water" size={14} /> Air minum layak</span>
            <span><Icon name="internet" size={14} /> Internet pengajaran</span>
            <span><Icon name="computer" size={14} /> Komputer pengajaran</span>
          </span>
        </figcaption>
      </figure>
    </div>
  </section>

  <section id="fitur" class="eq-container showcase" aria-labelledby="showcase-title">
    <div class="showcase-header" data-motion="fade">
      <div>
        <h2 id="showcase-title">Bukan sekadar tabel.<br /><span>Peta GIS dan simulasi nyata.</span></h2>
        <p>Jelajahi ketimpangan fasilitas pendidikan antarprovinsi secara interaktif, lalu uji skenario alokasi anggaran langsung di browser tanpa login.</p>
      </div>
      <div class="showcase-tabs" role="tablist" aria-label="Eksplorasi fitur utama Equora">
        <button
          type="button"
          role="tab"
          id="tab-explorer"
          aria-selected={activeShowcase === 'explorer'}
          aria-controls="panel-showcase"
          class="showcase-tab"
          class:active={activeShowcase === 'explorer'}
          onclick={() => (activeShowcase = 'explorer')}
        >
          <Icon name="compass" size={17} />
          <span>{showcaseModes.explorer.tabLabel}</span>
        </button>
        <button
          type="button"
          role="tab"
          id="tab-studio"
          aria-selected={activeShowcase === 'studio'}
          aria-controls="panel-showcase"
          class="showcase-tab"
          class:active={activeShowcase === 'studio'}
          onclick={() => (activeShowcase = 'studio')}
        >
          <Icon name="sliders" size={17} />
          <span>{showcaseModes.studio.tabLabel}</span>
        </button>
      </div>
    </div>

    <div
      id="panel-showcase"
      role="tabpanel"
      aria-labelledby={activeShowcase === 'explorer' ? 'tab-explorer' : 'tab-studio'}
      class="showcase-panel"
      data-motion="scale"
    >
      <div class="showcase-frame">
        <div class="window-chrome" aria-hidden="true">
          <span class="window-dots"><span></span><span></span><span></span></span>
          <span class="window-url">{currentShowcase.url}</span>
        </div>
        <img
          src={currentShowcase.image}
          alt={currentShowcase.alt}
          width="1280"
          height="800"
          decoding="async"
        />
      </div>

      <div class="showcase-copy">
        <span class="showcase-kicker">{currentShowcase.kicker}</span>
        <h3>{currentShowcase.title}</h3>
        <p>{currentShowcase.description}</p>
        <div class="showcase-highlights">
          <p class="highlights-title">{currentShowcase.highlightsTitle}</p>
          <dl>
            {#each currentShowcase.highlights as item}
              <div>
                <dt>{item.label}</dt>
                <dd>{item.value}</dd>
              </div>
            {/each}
          </dl>
        </div>
        <a class="landing-button primary showcase-cta" href={currentShowcase.ctaHref}>
          <span>{currentShowcase.ctaLabel}</span>
          <Icon name="arrow" size={16} />
        </a>
      </div>
    </div>
  </section>

  <section id="alur" class="eq-container workflow" aria-labelledby="workflow-title">
    <div class="section-intro" data-motion="left">
      <h2 id="workflow-title">Dari data.<br /><span>Ke pilihan yang terukur.</span></h2>
      <p>Mulai dari daerah Anda. Pahami datanya terlebih dahulu, lalu coba simulasi jika ingin melihat pilihan alokasi.</p>
    </div>
    <ol class="workflow-list">
      <li data-motion="right">
        <span class="step-number">01</span>
        <div><h3>Kenali kondisi daerah Anda</h3><p>Pilih provinsi dan jenjang sekolah. Baca arti angka fasilitas serta sumbernya, lalu tambahkan pembanding jika perlu.</p><a href="/daerah">Lihat kondisi daerah</a></div>
      </li>
      <li data-motion="right" data-motion-delay="90">
        <span class="step-number">02</span>
        <div><h3>Tentukan prioritasnya</h3><p>Atur bobot kebutuhan, biaya per paket, kapasitas, dan anggaran sesuai asumsi yang ingin diuji.</p><a href="/studio">Atur simulasi</a></div>
      </li>
      <li data-motion="right" data-motion-delay="180">
        <span class="step-number">03</span>
        <div><h3>Sandingkan hasilnya</h3><p>Bandingkan skenario tersimpan. Periksa perubahan alokasi, penggunaan anggaran, dan pemerataan wilayah.</p><a href="/compare">Bandingkan skenario</a></div>
      </li>
    </ol>
  </section>

  <section class="scenario-section" aria-labelledby="scenario-title">
    <div class="scenario-copy" data-motion="left">
      <h2 id="scenario-title"><span>Satu anggaran.</span><br />Banyak kemungkinan.</h2>
      <p>Bobot dan batasan yang berbeda dapat menghasilkan alokasi yang berbeda. Beri ruang untuk mengujinya sebelum menarik kesimpulan.</p>
      <a class="landing-button light" href="/studio">Coba skenario Anda</a>
    </div>
    <dl class="scenario-factors" data-motion="pop" data-motion-delay="100">
      <div><dt>Kebutuhan</dt><dd>Sanitasi, air, internet, komputer.</dd></div>
      <div><dt>Batasan</dt><dd>Anggaran, biaya, kapasitas, pemerataan.</dd></div>
      <div><dt>Jejak keputusan</dt><dd>Parameter, versi data, hasil tersimpan.</dd></div>
    </dl>
    <p class="scenario-note">Simulasi berbasis data dan asumsi. Bukan keputusan anggaran resmi.</p>
  </section>

  <section id="peran" class="eq-container roles" aria-labelledby="roles-title">
    <div class="section-intro" data-motion="down">
      <h2 id="roles-title">Satu platform.<br /><span>Batasan peran yang jelas.</span></h2>
      <p>Alur interaksi dipisahkan antara eksplorasi masyarakat umum, simulasi kebijakan pemerintah, dan tata kelola impor data oleh admin.</p>
    </div>
    <div class="role-cards">
      <article class="role-card" data-motion="left">
        <div class="role-header">
          <span class="role-badge">Akses Terbuka · Tanpa Login</span>
          <h3>Masyarakat Umum & Warga</h3>
        </div>
        <p>Memantau kondisi fasilitas sekolah di provinsi sendiri, membandingkan terhadap median nasional di peta GIS, serta menelusuri bukti sel sumber asli.</p>
        <div class="role-links">
          <a href="/daerah">Profil Daerah Saya</a>
          <a href="/explore">Peta GIS Explorer</a>
        </div>
      </article>
      <article class="role-card" data-motion="scale" data-motion-delay="90">
        <div class="role-header">
          <span class="role-badge">Decision Support · Simulasi</span>
          <h3>Perencana & Pemerintah</h3>
        </div>
        <p>Menguji bobot prioritas MCDA dan batasan anggaran dengan solver CP-SAT, melihat peta tingkat urgensi alokasi, serta mengunduh Memo Kebijakan PDF.</p>
        <div class="role-links">
          <a href="/studio">Studio Simulasi</a>
          <a href="/compare">Bandingkan Skenario</a>
        </div>
      </article>
      <article class="role-card" data-motion="right" data-motion-delay="180">
        <div class="role-header">
          <span class="role-badge">Otorisasi Token · Audit ETL</span>
          <h3>Administrator Data</h3>
        </div>
        <p>Memverifikasi manifest dataset Kemendikdasmen (SHA-256 checksum, skema kolom, dan cakupan wilayah) melalui pipeline ETL modular sebelum rilis aktif.</p>
        <div class="role-links">
          <a href="/methodology">Audit & Metodologi</a>
          <a href="/datasets">Katalog Dataset</a>
        </div>
      </article>
    </div>
  </section>

  <section id="sumber" class="eq-container sources" aria-labelledby="sources-title">
    <div class="section-intro" data-motion="left">
      <h2 id="sources-title">Angka yang jelas.<br /><span>Sumber yang terbuka.</span></h2>
      <p>Empat indikator inti dari portal data Kemendikdasmen. Periksa definisi, satuan, dan cakupannya sebelum digunakan.</p>
      <a class="text-link" href="/datasets">Periksa katalog dataset</a>
    </div>
    <div class="source-list">
      {#each sources as source, index}
        <a class="source-row" data-motion="right" data-motion-delay={index * 65} href={'https://data.kemendikdasmen.go.id/dataset/p/prioritas-data/' + source.slug}>
          <h3><Icon name={source.icon} size={20} /><span>{source.name}</span></h3>
          <span>{source.unit} · 2025</span>
          <span class="publisher">Kemendikdasmen</span>
        </a>
      {/each}
      <p class="source-note">Data lokal berstatus review. Seluruh berkas diverifikasi dengan checksum SHA-256 dan pelacakan sel sumber; periode rilis serta ketentuan lisensi dapat diperiksa langsung pada halaman penerbit Kemendikdasmen.</p>
    </div>
  </section>

  <section id="metode" class="eq-container method" aria-labelledby="method-title">
    <div class="section-intro" data-motion="right">
      <h2 id="method-title">Pahami alasannya.<br /><span>Kenali batasannya.</span></h2>
      <p>Data, asumsi, dan metode selalu menjadi bagian dari cara membaca hasil.</p>
      <a class="text-link" href="/methodology">Baca metodologi</a>
    </div>
    <div class="method-details" data-motion="unfold" data-motion-delay="90">
      <details open>
        <summary>Bagaimana prioritas disusun?</summary>
        <p>Indikator kebutuhan digabung dengan bobot nonnegatif yang berjumlah 100%. MCDA membentuk skor kebutuhan; solver CP-SAT menghitung alokasi berdasarkan anggaran, biaya, kapasitas, dan batasan yang dipilih.</p>
      </details>
      <details>
        <summary>Bagaimana data kosong diperlakukan?</summary>
        <p>Nilai hilang bukan nol. Wilayah yang tidak memenuhi kelengkapan data dilaporkan dalam cakupan analisis. Perbandingan perlu memakai periode, jenjang, dan satuan yang setara.</p>
      </details>
      <details>
        <summary>Apa arti hasil alokasi?</summary>
        <p>Hasil menyatakan alokasi paket pada asumsi yang digunakan. Satu paket bukan bukti satu sekolah terbantu, dan hasil simulasi bukan prediksi dampak atau keputusan anggaran resmi.</p>
      </details>
      <details>
        <summary>Apakah semua skenario memiliki solusi?</summary>
        <p>Tidak selalu. Anggaran dan batasan dapat saling bertentangan. Periksa status solver untuk membedakan solusi optimal, solusi layak, proses yang belum menemukan solusi, dan skenario yang terbukti tidak layak.</p>
      </details>
    </div>
  </section>

  <section class="eq-container closing" aria-label="Mulai menggunakan Equora" data-motion="pop">
    <h2>Mulai dari pertanyaan<br /><span>yang ingin Anda jawab.</span></h2>
    <a class="landing-button primary" href="/daerah">Lihat pendidikan di daerah saya</a>
    <p>Pilih provinsi dan baca kondisi fasilitas sekolah tanpa login.</p>
  </section>
</PublicShell>

<style>
  .landing-hero { padding-top: 44px; }
  .landing-progress { position: fixed; inset: 0 0 auto; z-index: 50; height: 3px; background: var(--eq-primary); transform-origin: left; scale: var(--landing-progress, 0) 1; pointer-events: none; }
  .hero-copy { text-align: center; margin-inline: auto; max-width: 860px; }
  .hero-eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    margin-bottom: 20px;
    border-radius: 999px;
    border: 1px solid #d5e4f8;
    background: #f3f8ff;
    color: var(--eq-primary-hover);
    font-size: 13px;
    font-weight: 600;
    letter-spacing: -0.01em;
  }
  .eyebrow-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--eq-primary);
    flex-shrink: 0;
  }
  h1 { font-size: clamp(3.1rem, 6.2vw, 5.2rem); line-height: 1.03; font-weight: 620; letter-spacing: -0.04em; color: var(--eq-primary); }
  h1 > span { color: #637489; }
  .hero-copy > p:not(.hero-eyebrow) { max-width: 590px; margin: 22px auto 0; color: var(--eq-text-secondary); font-size: 17px; line-height: 1.7; }
  .hero-actions { display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 16px 26px; margin-top: 28px; }
  .landing-button { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 52px; padding: 12px 22px; border-radius: 12px; font-size: 16px; font-weight: 600; text-decoration: none; transition: background-color 160ms ease, translate 180ms ease, box-shadow 180ms ease; }
  .primary { background: var(--eq-primary); color: white; }
  .primary:hover { background: var(--eq-primary-hover); }
  .light { background: white; color: var(--eq-primary-hover); }
  .light:hover { background: var(--eq-primary-tint); }
  .text-link { display: inline-flex; align-items: center; min-height: 44px; font-size: 14px; font-weight: 550; text-decoration-color: #afb5bb; text-underline-offset: 5px; }
  .text-link:hover { text-decoration-color: currentColor; }

  .quick-jump {
    margin: 26px auto 0;
    max-width: 580px;
    display: flex;
    align-items: stretch;
    gap: 10px;
    padding: 8px;
    border-radius: 16px;
    border: 1px solid #d7e2ef;
    background: #f8fbff;
    box-shadow: 0 6px 24px rgb(18 100 216 / 6%);
  }
  .quick-jump-field {
    position: relative;
    flex: 1 1 auto;
    min-width: 0;
    display: flex;
    align-items: center;
  }
  .quick-jump-icon {
    position: absolute;
    left: 14px;
    display: inline-flex;
    color: var(--eq-primary);
    pointer-events: none;
  }
  .quick-jump select {
    width: 100%;
    min-height: 48px;
    padding: 10px 14px 10px 42px;
    border: 1px solid transparent;
    border-radius: 10px;
    background: #fff;
    color: var(--eq-text);
    font-size: 14.5px;
    font-weight: 500;
    cursor: pointer;
  }
  .quick-jump select:focus-visible {
    outline: 2px solid var(--eq-focus);
    outline-offset: 2px;
  }
  .quick-jump-button {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    min-height: 48px;
    padding: 10px 18px;
    border: 1px solid #163a5f;
    border-radius: 10px;
    background: #163a5f;
    color: #fff;
    font-size: 14.5px;
    font-weight: 600;
    transition: background-color 160ms ease, transform 140ms ease;
  }
  .quick-jump-button:hover {
    background: #102b47;
  }

  .hero-metrics {
    margin: 34px auto 0;
    max-width: 1120px;
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    border: 1px solid #e2e8f0;
    border-radius: 18px;
    background: #fbfdff;
    overflow: hidden;
  }
  .metric-item {
    display: flex;
    flex-direction: column;
    gap: 4px;
    padding: 18px 20px;
    border-left: 1px solid #e6ecf4;
  }
  .metric-item:first-child { border-left: 0; }
  .metric-item dt {
    order: 2;
    font-size: 13px;
    font-weight: 650;
    color: var(--eq-text);
  }
  .metric-value {
    order: 1;
    margin: 0;
    font-size: clamp(1.35rem, 2.2vw, 1.7rem);
    font-weight: 700;
    letter-spacing: -0.03em;
    color: var(--eq-primary);
    font-variant-numeric: tabular-nums;
  }
  .metric-detail {
    order: 3;
    margin: 0;
    font-size: 12.5px;
    line-height: 1.45;
    color: var(--eq-text-secondary);
  }

  .product-preview { margin: 28px auto 0; max-width: 1120px; text-align: center; }
  .hero-figure {
    margin: 0;
    border-radius: 22px;
    border: 1px solid #e2e8f0;
    background: #fff;
    overflow: hidden;
    box-shadow: 0 14px 40px rgb(22 58 95 / 6%);
  }
  .school-illustration { display: block; width: 100%; height: auto; }
  .hero-caption {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px 18px;
    padding: 14px 22px;
    border-top: 1px solid #ebf0f6;
    background: #f8fbff;
    font-size: 13px;
    color: var(--eq-text-secondary);
    text-align: left;
  }
  .hero-caption > span:first-child { font-weight: 600; color: var(--eq-text); }
  .caption-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 16px;
  }
  .caption-pills > span {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    color: var(--eq-text-secondary);
    font-weight: 500;
  }
  .caption-pills :global(svg) { color: var(--eq-primary); flex-shrink: 0; }

  .showcase {
    padding-top: 104px;
    padding-bottom: 24px;
  }
  .showcase-header {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-end;
    justify-content: space-between;
    gap: 24px 36px;
    margin-bottom: 32px;
  }
  .showcase-header p {
    margin-top: 14px;
    max-width: 540px;
    color: var(--eq-text-secondary);
    font-size: 15px;
    line-height: 1.7;
  }
  .showcase-tabs {
    display: inline-flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 6px;
    border-radius: 14px;
    border: 1px solid #dce4ee;
    background: #f5f8fc;
  }
  .showcase-tab {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    min-height: 44px;
    padding: 9px 16px;
    border: 0;
    border-radius: 10px;
    background: transparent;
    color: var(--eq-text-secondary);
    font-size: 14px;
    font-weight: 600;
    transition: background-color 150ms ease, color 150ms ease, box-shadow 150ms ease;
  }
  .showcase-tab:hover {
    color: var(--eq-text);
  }
  .showcase-tab.active {
    background: #fff;
    color: var(--eq-primary);
    box-shadow: 0 2px 8px rgb(22 58 95 / 10%);
  }
  .showcase-panel {
    display: grid;
    grid-template-columns: minmax(0, 1.45fr) minmax(0, 1fr);
    gap: 32px;
    align-items: stretch;
    padding: 24px;
    border-radius: 24px;
    border: 1px solid #dce4ee;
    background: #f8fbff;
  }
  .showcase-frame {
    display: flex;
    flex-direction: column;
    border-radius: 16px;
    border: 1px solid #d5e0ec;
    background: #fff;
    overflow: hidden;
    box-shadow: 0 10px 28px rgb(22 58 95 / 8%);
  }
  .window-chrome {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 14px;
    border-bottom: 1px solid #e7edf5;
    background: #f4f7fb;
  }
  .window-dots {
    display: inline-flex;
    gap: 6px;
  }
  .window-dots span {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: #cbd5e1;
  }
  .window-url {
    font-size: 12px;
    font-weight: 600;
    color: #5b6b7f;
    padding: 3px 10px;
    border-radius: 6px;
    background: #fff;
    border: 1px solid #e2e8f0;
  }
  .showcase-frame img {
    display: block;
    width: 100%;
    height: auto;
    object-fit: cover;
  }
  .showcase-copy {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 8px 6px;
  }
  .showcase-kicker {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--eq-primary);
  }
  .showcase-copy h3 {
    margin-top: 10px;
    font-size: clamp(1.3rem, 2vw, 1.6rem);
    line-height: 1.25;
    color: var(--eq-text);
  }
  .showcase-copy > p {
    margin-top: 12px;
    font-size: 14.5px;
    line-height: 1.7;
    color: var(--eq-text-secondary);
  }
  .showcase-highlights {
    margin-top: 20px;
    padding: 16px 18px;
    border-radius: 14px;
    border: 1px solid #e1e9f3;
    background: #fff;
  }
  .highlights-title {
    font-size: 12px;
    font-weight: 650;
    color: var(--eq-text-secondary);
    margin-bottom: 10px;
  }
  .showcase-highlights dl {
    margin: 0;
    display: grid;
    gap: 8px;
  }
  .showcase-highlights dl > div {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 12px;
    padding-top: 8px;
    border-top: 1px solid #eef2f7;
    font-size: 13.5px;
  }
  .showcase-highlights dl > div:first-child {
    padding-top: 0;
    border-top: 0;
  }
  .showcase-highlights dt {
    font-size: 13.5px;
    font-weight: 550;
    color: var(--eq-text);
  }
  .showcase-highlights dd {
    margin: 0;
    font-size: 13.5px;
    font-weight: 650;
    color: var(--eq-primary-hover);
    text-align: right;
    font-variant-numeric: tabular-nums;
  }
  .showcase-cta {
    margin-top: 22px;
    align-self: flex-start;
  }

  .workflow, .roles, .sources, .method { display: grid; grid-template-columns: 1fr 1.15fr; gap: 80px; padding-block: 112px; }
  .roles { padding-bottom: 32px; }
  .role-cards { display: grid; gap: 18px; }
  .role-card { padding: 22px 24px; border: 1px solid #e8eaec; border-radius: 14px; background: var(--eq-surface); }
  .role-header { display: grid; gap: 6px; }
  .role-badge { font-size: 11px; font-weight: 650; text-transform: uppercase; letter-spacing: 0.05em; color: var(--eq-primary); }
  .role-card p { margin-top: 10px; color: var(--eq-text-secondary); font-size: 14px; line-height: 1.65; }
  .role-links { display: flex; flex-wrap: wrap; gap: 8px 20px; margin-top: 12px; }
  .role-links a { display: inline-flex; align-items: center; min-height: 44px; font-size: 13px; font-weight: 600; color: var(--eq-primary); }
  .section-intro { align-self: start; max-width: 425px; }
  h2 { font-size: clamp(2rem, 3.5vw, 3.2rem); line-height: 1.08; font-weight: 590; letter-spacing: -0.035em; }
  h2 span { color: #747b82; }
  .section-intro > p { margin-top: 22px; max-width: 360px; color: var(--eq-text-secondary); font-size: 15px; line-height: 1.7; }
  .section-intro > a { margin-top: 18px; }
  .workflow-list { list-style: none; padding: 0; margin: 0; }
  .workflow-list li { display: grid; grid-template-columns: 30px 1fr; gap: 18px; padding: 26px 0; border-top: 1px solid #e8eaec; }
  .workflow-list li:first-child { padding-top: 0; border-top: 0; }
  .step-number { padding-top: 2px; color: #737980; font-size: 12px; font-variant-numeric: tabular-nums; }
  h3 { font-size: 18px; font-weight: 600; letter-spacing: -0.02em; }
  .workflow-list p { margin-top: 9px; color: var(--eq-text-secondary); font-size: 14px; line-height: 1.7; }
  .workflow-list a { display: inline-flex; align-items: center; min-height: 44px; margin-top: 4px; font-size: 13px; font-weight: 600; }
  .scenario-section { width: min(1200px, calc(100% - 48px)); margin: 40px auto; padding: 68px 64px 30px; border-radius: 28px; background: #163a5f; color: #fff; display: grid; grid-template-columns: 1.2fr 1fr; gap: 56px 80px; box-sizing: border-box; }
  .scenario-copy h2 { font-size: clamp(2.8rem, 4.5vw, 4.1rem); }
  .scenario-copy h2 > span { color: #b8cee3; }
  .scenario-copy > p { max-width: 410px; color: #d0d7dd; font-size: 15px; line-height: 1.75; margin: 24px 0; }
  .scenario-factors { margin: 6px 0 0; align-self: center; }
  .scenario-factors > div { padding: 24px 0; border-top: 1px solid #496987; }
  .scenario-factors > div:first-child { padding-top: 0; border-top: 0; }
  .scenario-factors dt { font-size: 17px; font-weight: 550; }
  .scenario-factors dd { color: #bfc9d1; margin: 7px 0 0; font-size: 14px; }
  .scenario-note { grid-column: 1 / -1; font-size: 13px; color: #c5d6e6; border-top: 1px solid #496987; padding-top: 24px; }
  .sources { padding-bottom: 84px; }
  .source-row { display: grid; grid-template-columns: 1fr auto; gap: 8px 20px; padding: 24px 0; border-bottom: 1px solid #e8eaec; text-decoration: none; }
  .source-row:first-child { padding-top: 0; }
  .source-row h3 { display: flex; align-items: center; gap: 10px; }
  .source-row h3 :global(svg) { flex: 0 0 auto; color: var(--eq-primary); }
  .source-row:hover h3 { text-decoration: underline; text-underline-offset: 5px; }
  .source-row > span { color: #656b72; font-size: 13px; }
  .source-row > .publisher { grid-column: 1 / -1; }
  .source-note { color: #656b72; font-size: 13px; line-height: 1.7; margin-top: 22px; max-width: 520px; }
  .method { padding-top: 64px; border-top: 1px solid #e8eaec; }
  details { padding: 22px 0; border-bottom: 1px solid #e8eaec; }
  details:first-child { padding-top: 0; }
  summary { cursor: pointer; min-height: 44px; align-content: center; font-size: 15px; font-weight: 550; }
  details p { margin-top: 12px; font-size: 14px; line-height: 1.75; color: var(--eq-text-secondary); max-width: 500px; }
  .closing { text-align: center; padding-block: 40px 76px; }
  .closing .landing-button { margin-top: 28px; }
  .closing > p { margin-top: 16px; font-size: 13px; color: #656b72; }
  @media (prefers-reduced-motion: no-preference) {
    .hero-figure { translate: 0 calc(-1 * var(--preview-drift, 0px)); }
    .landing-progress { transition: scale 120ms linear; }
    .text-link { transition: color 180ms ease, text-decoration-color 180ms ease; }
    .workflow-list li { transition: border-color 180ms ease; }
    .step-number { transition: color 180ms ease, translate 180ms ease; }
    .workflow-list li:is(:hover, :focus-within) .step-number { color: var(--eq-primary); translate: 3px 0; }
    .workflow-list li:is(:hover, :focus-within) { border-color: var(--eq-primary); }
  }
  @media (prefers-reduced-motion: reduce) { .landing-progress { display: none; } }
  @media (min-width: 1024px) { .landing-hero { padding-top: 40px; } }
  @media (max-width: 960px) {
    .hero-metrics { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .metric-item:nth-child(odd) { border-left: 0; }
    .metric-item:nth-child(n + 3) { border-top: 1px solid #e6ecf4; }
    .showcase-panel { grid-template-columns: 1fr; padding: 18px; }
  }
  @media (max-width: 900px) {
    .workflow, .roles, .sources, .method { gap: 40px; grid-template-columns: 1fr 1fr; padding-block: 80px; }
    .scenario-section { padding: 48px 36px 28px; gap: 36px; }
    .source-row { grid-template-columns: 1fr; }
  }
  @media (max-width: 639px) {
    .landing-hero { padding-top: 32px; }
    .hero-eyebrow { font-size: 12px; padding: 5px 12px; margin-bottom: 16px; }
    h1 { font-size: clamp(2.65rem, 10.2vw, 3.8rem); }
    .hero-copy > p:not(.hero-eyebrow) { font-size: 15px; margin-top: 18px; max-width: 350px; }
    .desktop-break { display: none; }
    .hero-actions { gap: 8px 20px; margin-top: 22px; }
    .hero-actions .text-link { font-size: 13px; }
    .quick-jump { flex-direction: column; margin-top: 20px; padding: 8px; }
    .quick-jump-button { width: 100%; }
    .hero-metrics { margin-top: 24px; }
    .metric-item { padding: 14px; }
    .product-preview { margin-top: 22px; }
    .hero-figure { border-radius: 16px; }
    .hero-caption { padding: 12px 14px; font-size: 12.5px; }
    .showcase { padding-top: 64px; }
    .showcase-tabs { width: 100%; }
    .showcase-tab { flex: 1 1 auto; justify-content: center; font-size: 13px; padding: 9px 12px; }
    .showcase-panel { padding: 14px; gap: 20px; border-radius: 18px; }
    .showcase-cta { width: 100%; }
    .workflow, .roles, .sources, .method { grid-template-columns: 1fr; gap: 34px; padding-block: 64px; }
    h2 { font-size: 32px; }
    .section-intro > p { margin-top: 18px; }
    .workflow-list li { padding-block: 20px; }
    .scenario-section { width: calc(100% - 24px); margin: 24px auto; padding: 38px 20px 24px; grid-template-columns: 1fr; gap: 28px; border-radius: 20px; }
    .scenario-copy h2 { font-size: 40px; }
    .scenario-copy > p { font-size: 14px; }
    .scenario-factors > div { padding-block: 18px; }
    .sources { padding-bottom: 52px; }
    .method { padding-top: 52px; }
    .closing { padding-block: 24px 56px; }
    .closing h2 { font-size: 32px; }
  }
</style>
