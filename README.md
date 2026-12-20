# Network Infrastructure Practicum

A step-by-step, hands-on practicum for building and administering the network of a small two-office company: routers, Linux servers, a domain, file and web services, and secure links between sites.

The whole course is a **single self-contained HTML page**. There is nothing to install, no build step, and no external dependencies: all text, commands, and screenshots are inside one file.

**Live version:** <https://totallynotstudent.github.io/BackupMaterials/>

---

## What you will build

Two offices, **HQ** and **BR**, connected through an ISP router and a tunnel of your own. Each office has a router, a server, and (in HQ) a client workstation. By the end, the sites can reach each other, share files, authenticate users in a domain, serve web applications, and exchange traffic over an encrypted link.

```
        HQ office                 ISP                 BR office
  ┌──────────────────┐      ┌───────────┐      ┌──────────────────┐
  │ HQ-CLI   HQ-SRV  │      │           │      │          BR-SRV  │
  │     \     /      │      │    ISP    │      │            |     │
  │      HQ-RTR ─────┼──────┤  router   ├──────┼──────── BR-RTR   │
  └──────────────────┘      └───────────┘      └──────────────────┘
              └──────────── tunnel ─────────────────┘
```

## Course structure

26 tasks in three parts. Each task has a statement and a worked, step-by-step solution with copy-ready commands and screenshots.

<details>
<summary><strong>Part 1. Network foundations</strong> (11 tasks)</summary>

1. Basic device configuration
2. Internet access on the ISP router
3. Local user accounts on HQ-SRV and BR-SRV
4. Switching in the HQ segment
5. Secure remote access on HQ-SRV and BR-SRV
6. IP tunnel between HQ-RTR and BR-RTR
7. Dynamic routing on HQ-RTR and BR-RTR
8. Dynamic address translation on HQ-RTR and BR-RTR
9. DHCP for the HQ-CLI network
10. Name resolution (DNS) for the HQ and BR offices
11. Time zone on all devices

</details>

<details>
<summary><strong>Part 2. Services and network administration</strong> (11 tasks)</summary>

1. Samba domain controller on BR-SRV
2. File storage on HQ-SRV
3. NFS server on HQ-SRV
4. Network time with chrony on the ISP router
5. Ansible on BR-SRV
6. Containerized `testapp` web application on BR-SRV
7. Web application on HQ-SRV
8. Static port translation on the routers
9. nginx as a reverse proxy on ISP
10. Web-based authentication on ISP
11. Installing a browser on HQ-CLI

</details>

<details>
<summary><strong>Part 3. Operations and maintenance</strong> (4 tasks)</summary>

1. Importing users into the `au-team.irpo` domain
2. Certificate authority on HQ-SRV
3. Upgrading the IP tunnel to an encrypted one
5. CUPS print server on HQ-SRV

</details>

> Task numbers follow the original course, so Part 3 has no task 4.

## Features

- **One file, zero dependencies.** Works offline once downloaded.
- **Copy buttons** on every code block.
- **Search** across all task titles and text.
- **Progress tracking.** Mark tasks as done; progress is stored in your browser (`localStorage`) and never leaves your device.
- **Previous / next navigation** between tasks.
- **Deep links.** Every task has its own URL fragment, for example `#m2-t3` opens Part 2, task 3.
- **Responsive layout** for desktop and mobile, with automatic light and dark themes.
- **Print-friendly** styles for the open task.

## Usage

**Open locally.** Download `index.html` and open it in any modern browser.

**Host it on GitHub Pages.**

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Save. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

**Link to a specific task.** Append the task ID to the URL:

| Part | URL fragment |
| --- | --- |
| Part 1, task *N* | `#m1-tN` |
| Part 2, task *N* | `#m2-tN` |
| Part 3, task *N* | `#m3-tN` |

## Embedding in your own site

All styles are scoped under the `.d26` prefix, so the page can be dropped into an existing site without clashing with its CSS.

1. Copy the contents of the `<style>` block, the `<div class="d26" id="d26">…</div>` block, and the `<script>` block.
2. Delete the two lines marked `standalone page only` at the top of the stylesheet.
3. Paste them into your page. Navigation works through `#` links, so no server-side routing is required.

Colors, fonts, and spacing are CSS variables defined on `.d26`, so retheming takes only a few edits.

## Repository contents

```
.
├── index.html   # the complete course (text, code, images, styles, scripts)
└── README.md
```

## Browser support

Current versions of Chrome, Edge, Firefox, and Safari. JavaScript is needed for navigation and search; without it, all tasks are shown one after another on a single page.

## Notes

- The commands and configurations are written for a specific lab environment (hostnames, addresses, and domain names are examples). Adapt them before using them anywhere else.
- Screenshots are embedded as lossless WebP and PNG images.

## License

Add the license of your choice here (for example, MIT for the page code and a separate notice for the course text and images).
