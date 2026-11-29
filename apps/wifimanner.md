---
layout: page
title: Wi-Fi Manner
meta-title: Wi-Fi Manner for Windows | Wi-Fi 6 Capture and 802.11 Analysis | Xenkuo Industry
subtitle: Wi-Fi Manner is a Windows workbench for WiFi Man capture devices. Discover and connect the device, visualize live Wi-Fi traffic, and analyze pcapng files offline with a protocol timeline and per-device connection states.
permalink: /apps/wifimanner/
share-img: https://xenkuo.github.io/img/apps/wifimanner-live-scan.png
share-img-alt: Wi-Fi Manner live Wi-Fi scan showing access points, channels, and signal strength
software_application:
  name: Wi-Fi Manner
  category: DeveloperApplication
  operating_system: Windows 10 version 1809 or later; Windows 11 (x64)
  store_url: https://apps.microsoft.com/detail/9NBT5F55QT68?utm_source=xenkuo.github.io&utm_medium=software_page&utm_campaign=wifimanner
  screenshots:
    - https://xenkuo.github.io/img/apps/wifimanner-live-scan.png
    - https://xenkuo.github.io/img/apps/wifimanner-airtime.png
    - https://xenkuo.github.io/img/apps/wifimanner-connection.png
  features:
    - Automatic discovery and connection to WiFi Man capture devices
    - Live capture visualization with channels, bands, and signal strength
    - Offline pcapng analysis with a layered 802.11 protocol timeline
    - Per-device connection state tracking from probe to EAPOL handshake
    - Filters for 2.4 GHz, 5 GHz, and 6 GHz networks in live scan
    - No telemetry; capture data stays on the device
faqs:
  - question: What does Wi-Fi Manner do with a WiFi Man device?
    answer: Wi-Fi Manner discovers WiFi Man on the local network, connects to it, and starts a live capture session. Frames are visualized in real time and can be saved for offline analysis.
  - question: Can I use Wi-Fi Manner without the hardware?
    answer: Yes. The live Wi-Fi scan works on any Windows machine with a Wi-Fi adapter and shows SSID, BSSID, channel, band, channel width, RSSI, and signal strength.
  - question: What can I analyze in an offline capture?
    answer: You can inspect pcapng files, follow the protocol timeline across 802.11 and upper-layer traffic, group frames by device, and track each station through probe, authentication, association, and EAPOL handshake.
  - question: Which features are free and which need the full-feature unlock?
    answer: Live scanning, device discovery, device connection, and live capture visualization are unrestricted. The protocol timeline and offline pcapng parsing have packet / connection limits until the full-feature unlock is activated.
  - question: How do I unlock the full analysis features?
    answer: The full-feature unlock is available with the WiFi Man bundle on Taobao. See the shop listing for current pricing and terms.
  - question: Does Wi-Fi Manner upload my capture data?
    answer: No. Wi-Fi Manner has no telemetry and keeps capture data and settings on the local device.
  - question: Which Windows versions are supported?
    answer: The Microsoft Store build targets x64 Windows 10 version 1809 or later and Windows 11.
---

<main class="detail-page">
  <section class="detail-hero">
    <div>
      <p class="eyebrow">Wi-Fi Manner · WiFi Man companion · 802.11 capture and analysis · Windows</p>
      <h1>See the capture.<br>Understand the failure.</h1>
      <p>Discover a WiFi Man device on your network, connect, and watch live frames in real time. Then reopen the capture offline and follow each device through the protocol timeline.</p>
      <a class="store-button" href="{{ page.software_application.store_url }}" target="_blank" rel="noopener noreferrer">Get it from Microsoft Store <span aria-hidden="true">↗</span></a>
    </div>
    <img src="{{ '/img/apps/wifimanner-live-scan.png' | relative_url }}" alt="Wi-Fi Manner live Wi-Fi scan">
  </section>

  <section class="feature-section">
    <h2>Built around the WiFi Man workflow</h2>
    <div class="feature-grid">
      <div><strong>Auto discovery</strong><p>Find WiFi Man on the local network and connect without manual setup.</p></div>
      <div><strong>Live capture</strong><p>Watch frames arrive in real time with channels, bands, and signal levels.</p></div>
      <div><strong>Offline analysis</strong><p>Reopen pcapng files and inspect traffic without a live device.</p></div>
      <div><strong>Connection states</strong><p>Follow each station from probe request through authentication, association, and EAPOL.</p></div>
    </div>
  </section>

  <section class="gallery-grid">
    <figure><img src="{{ '/img/apps/wifimanner-airtime.png' | relative_url }}" alt="Wi-Fi Manner airtime and protocol timeline"><figcaption>Protocol timeline and airtime</figcaption></figure>
    <figure><img src="{{ '/img/apps/wifimanner-connection.png' | relative_url }}" alt="Wi-Fi Manner device connection analysis"><figcaption>Device connection analysis</figcaption></figure>
  </section>

  <section class="tier-section">
    <h2>Free to capture, unlocked to go deeper</h2>
    <p class="tier-intro">The hardware workflow is open to everyone. Only the deep offline analysis tools have limits.</p>
    <div class="tier-grid">
      <div class="tier-card">
        <h3>Unrestricted</h3>
        <ul>
          <li>Live Wi-Fi scanning and band filters</li>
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
          <li>Full per-device connection tracking</li>
          <li>Large capture file analysis</li>
        </ul>
      </div>
    </div>
    <a class="store-button" href="https://item.taobao.com/item.htm?id=1064811923597&utm_source=xenkuo.github.io&utm_medium=software_page&utm_campaign=wifimanner" target="_blank" rel="noopener noreferrer">View the WiFi Man bundle <span aria-hidden="true">↗</span></a>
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

  {% include related-tools.html current='/apps/wifimanner/' %}

  <section class="detail-footer">
    <h2>A complete capture and analysis workflow</h2>
    <p>Wi-Fi Manner handles discovery, live capture, and offline analysis. WiFi Man provides the reliable Wi-Fi 6 radio behind it. Together they cover the path from radio frame to readable answer.</p>
    <a class="store-button" href="{{ '/apps/wifiman/' | relative_url }}">Explore WiFi Man <span aria-hidden="true">→</span></a>
  </section>
</main>
