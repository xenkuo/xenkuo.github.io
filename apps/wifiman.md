---
layout: page
title: WiFi Man
meta-title: WiFi Man Wi-Fi 6 Capture Device | Xenkuo Industry
subtitle: WiFi Man is a Wi-Fi 6 capture device for 802.11 protocol development. Plug one cable, discover it automatically in Wi-Fi Manner, capture live traffic, and analyze it offline with Wireshark.
permalink: /apps/wifiman/
share-img: https://xenkuo.github.io/img/apps/wifiman-hero.png
share-img-alt: WiFi Man Wi-Fi 6 capture device
product:
  name: WiFi Man
  category: NetworkCaptureDevice
  chipset: MediaTek MT7981B
  wireless: Wi-Fi 6 dual-band 2.4/5 GHz, 2x2
  capture: Monitor mode with Radiotap header and noise-floor data
  shop_url: https://item.taobao.com/item.htm?id=1064811923597
  companion_app: https://xenkuo.github.io/apps/wifimanner/
faqs:
  - question: What is WiFi Man used for?
    answer: WiFi Man is a dedicated Wi-Fi 6 capture device for 802.11 protocol development, wireless security auditing, network troubleshooting, and ESP32 / IoT device debugging. It captures monitor-mode frames with Radiotap headers and noise-floor data, then hands them to Wireshark or Wi-Fi Manner for analysis.
  - question: Do I need to install any driver or special software?
    answer: No. WiFi Man exposes a capture interface over the network. Connect its 2.5G port to your PC with the included cable and capture remotely through SSH with Wireshark, or let Wi-Fi Manner discover the device and start a live session automatically. Windows, macOS, and Linux are supported through SSH.
  - question: How does it work with Wi-Fi Manner?
    answer: Wi-Fi Manner discovers WiFi Man on the local network, connects to it, and shows live capture and visualization in real time. Recorded captures can be reopened offline for pcapng analysis, protocol timeline reconstruction, and per-device connection state tracking.
  - question: What is free and what needs the unlock?
    answer: Live Wi-Fi scanning, device discovery, device connection, and live capture visualization are unrestricted in Wi-Fi Manner. The protocol timeline and offline pcapng frame analysis have packet / connection limits until the full-feature unlock is activated. Details are shown on the shop listing.
  - question: Does it capture Wi-Fi 6 and 6 GHz?
    answer: WiFi Man is a Wi-Fi 6 dual-band device covering 2.4 GHz and 5 GHz with 2x2 antennas. It does not include a 6 GHz radio.
  - question: Can I use it without Wi-Fi Manner?
    answer: Yes. WiFi Man works with any packet analyzer that supports SSH remote capture, including Wireshark. Wi-Fi Manner adds automatic discovery, live visualization, and an offline analysis workflow.
  - question: What is in the box?
    answer: The capture unit, a USB-C 5V/3A power cable, and a Cat6 Ethernet cable. The device is pre-flashed and comes on an acrylic desktop stand.
---

<main class="detail-page">
  <section class="detail-hero">
    <div>
      <p class="eyebrow">WiFi Man · Wi-Fi 6 capture device · 802.11 protocol analysis</p>
      <h1>Capture the air,<br>not the guesswork.</h1>
      <p>A dedicated Wi-Fi 6 capture device with monitor mode, Radiotap headers, and noise-floor data. Connect one cable and capture reliably for protocol development, wireless troubleshooting, and ESP32 debugging.</p>
      <a class="store-button buy-button" href="{{ page.product.shop_url }}" target="_blank" rel="noopener noreferrer">View on Taobao <span aria-hidden="true">↗</span></a>
      <p class="buy-note">Hardware + Wi-Fi Manner bundle under ¥1,000. Final price is shown on the shop listing.</p>
    </div>
    <img src="{{ '/img/apps/wifiman-hero.png' | relative_url }}" alt="WiFi Man Wi-Fi 6 capture device">
  </section>

  <section class="feature-section">
    <h2>From cable to answer</h2>
    <div class="feature-grid">
      <div><strong>1. Connect</strong><p>Plug the 2.5G port into your PC and power the device over USB-C. No driver installation.</p></div>
      <div><strong>2. Discover</strong><p>Wi-Fi Manner finds WiFi Man on the local network and connects automatically.</p></div>
      <div><strong>3. Capture</strong><p>Start a live monitor-mode session with Radiotap and noise-floor data, or capture from Wireshark over SSH.</p></div>
      <div><strong>4. Analyze</strong><p>Reopen the pcapng offline, rebuild the connection timeline, and identify the exact failure point.</p></div>
    </div>
  </section>

  <section class="gallery-grid">
    <figure><img src="{{ '/img/apps/wifiman-connection.png' | relative_url }}" alt="WiFi Man connection diagram"><figcaption>Connection and capture flow</figcaption></figure>
    <figure><img src="{{ '/img/apps/wifiman-comparison.png' | relative_url }}" alt="WiFi Man compared with dedicated capture devices"><figcaption>Hardware comparison</figcaption></figure>
  </section>

  <section class="feature-section">
    <h2>Built for protocol work</h2>
    <div class="feature-grid">
      <div><strong>Wi-Fi 6 dual-band</strong><p>2.4 GHz and 5 GHz, 2x2 antennas on a MediaTek MT7981B dual-core 1.3 GHz platform.</p></div>
      <div><strong>Clean capture data</strong><p>Monitor mode with Radiotap headers, noise-floor values, and complete 802.11 metadata.</p></div>
      <div><strong>Wireshark native</strong><p>SSH remote capture works with the analyzer you already know. Windows, macOS, and Linux.</p></div>
      <div><strong>Focused hardware</strong><p>The USB 3.0 host port is reserved for firmware, avoiding 2.4 GHz interference from external storage.</p></div>
    </div>
  </section>

  <section class="gallery-grid">
    <figure><img src="{{ '/img/apps/wifiman-features.png' | relative_url }}" alt="WiFi Man feature overview"><figcaption>Capture features</figcaption></figure>
    <figure><img src="{{ '/img/apps/wifiman-specs.png' | relative_url }}" alt="WiFi Man technical specifications"><figcaption>Technical specifications</figcaption></figure>
  </section>

  <section class="tier-section">
    <h2>Free where it matters</h2>
    <p class="tier-intro">Wi-Fi Manner keeps the full capture workflow open. The unlock applies only to deep offline analysis.</p>
    <div class="tier-grid">
      <div class="tier-card">
        <h3>No unlock required</h3>
        <ul>
          <li>Live Wi-Fi scanning</li>
          <li>WiFi Man device discovery</li>
          <li>Device connection and control</li>
          <li>Live capture visualization</li>
        </ul>
      </div>
      <div class="tier-card tier-card--unlock">
        <h3>Full-feature unlock</h3>
        <ul>
          <li>Unlimited protocol timeline</li>
          <li>Unlimited offline pcapng parsing</li>
          <li>Per-device connection state tracking</li>
          <li>Large capture file analysis</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="faq-section">
    <h2>Frequently asked questions</h2>
    <div class="faq-list">
      {% for item in page.faqs %}
      <details>
        <summary>{{ item.question | escape }}</summary>
        <p>{{ item.answer | escape }}</p>
      </details>
      {% endfor %}
    </div>
  </section>

  {% include related-tools.html current='/apps/wifiman/' %}

  <section class="detail-footer">
    <h2>A capture device with a complete workflow</h2>
    <p>Use WiFi Man with Wireshark for a familiar capture workflow, or pair it with Wi-Fi Manner for automatic discovery, live visualization, and offline protocol analysis in one place.</p>
    <a class="store-button" href="{{ page.product.companion_app | relative_url }}">Explore Wi-Fi Manner <span aria-hidden="true">→</span></a>
  </section>
</main>
