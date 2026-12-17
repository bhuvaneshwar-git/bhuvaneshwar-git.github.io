---
title: "Wireshark Lab 1: HTTP Protocol Analysis"
date: 2026-12-15
categories: [Network, Wireshark]
---

## Objective & Lab Environment

Analyze basic HTTP/1.1 GET/response interactions, header fields, and packet-level visibility using Wireshark.

- **OS & Browser:** Linux (`x86_64`), Firefox 140 (HTTP/3 & QUIC disabled)
- **Tool:** Wireshark
- **Target Endpoint:** `gaia.cs.umass.edu` (`128.119.245.12`)
- **Reference:** [Kurose & Ross — Wireshark HTTP Lab v9.0](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf)

---

## 1. The Basic HTTP GET/Response Interaction

### Steps Performed
1. Started Wireshark with the display filter set to `http` and began capturing after waiting ~1 minute.
2. Opened `http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html` in the browser.
3. Stopped the capture and inspected the `GET` and `200 OK` frames.

### Questions & Findings

**1. Is your browser running HTTP version 1.0, 1.1, or 2? What version of HTTP is the server running?**  
**Answer:** Both the browser and the server are running **HTTP/1.1**.

![HTTP Version](/assets/images/wireshark-lab1/lab1-1.png)

**2. What languages (if any) does your browser indicate that it can accept to the server?**  
**Answer:** The browser indicates `en-US,en;q=0.5` in the `Accept-Language` header.

![Accept-Language Header](/assets/images/wireshark-lab1/lab1-2.png)

**3. What is the IP address of your computer? What is the IP address of the `gaia.cs.umass.edu` server?**  
**Answer:** Computer IP: `10.80.3.35` | Server IP (`gaia.cs.umass.edu`): `128.119.245.12`.

![IP Addresses](/assets/images/wireshark-lab1/lab1-3.png)

**4. What is the status code returned from the server to your browser?**  
**Answer:** `200 OK`.

![Status Code](/assets/images/wireshark-lab1/lab1-4.png)

**5. When was the HTML file that you are retrieving last modified at the server?**  
**Answer:** `Tue, 28 Oct 2025 05:59:01 GMT`.

![Last Modified](/assets/images/wireshark-lab1/lab1-5.png)

**6. How many bytes of content are being returned to your browser?**  
**Answer:** `246` bytes.

![Content Length](/assets/images/wireshark-lab1/lab1-6.png)

**7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.**  
**Answer:** **Yes.** The top packet-listing window only shows a one-line summary (`GET /wireshark-labs/HTTP-wireshark-file1.html HTTP/1.1`), whereas the raw ASCII data in the packet-content window displays full headers—such as **`User-Agent:`** (browser version), **`Host:`**, and **`Accept-Language:`**.

![Packet Content vs Packet Listing](/assets/images/wireshark-lab1/lab1-7.png)

## 2. The HTTP Conditional GET/Response Interaction

**8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an "IF-MODIFIED-SINCE" line in the HTTP GET?**  
**Answer:** No, for the first `GET` request there is no `If-Modified-Since` header.

![First HTTP GET Request](/assets/images/wireshark-lab1/lab2-1.png)

**9. Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?**  
**Answer:** Yes, the server responded with the contents of the file.

![First Server Response](/assets/images/wireshark-lab1/lab2-2.png)

**10. Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an "IF-MODIFIED-SINCE:" line in the HTTP GET? If so, what information follows the "IF-MODIFIED-SINCE:" header?**  
**Answer:** Yes, in the second `GET` request, the browser sent `If-Modified-Since: Tue, 28 Oct 2025 05:59:01 GMT`.

![Second HTTP GET Request](/assets/images/wireshark-lab1/lab2-3.png)

**11. What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the contents of the file? Explain.**  
**Answer:** The status code is `304 Not Modified`. The server did not respond with the file contents because the file had not been modified since the timestamp in the `If-Modified-Since` header.

![Second Server Response](/assets/images/wireshark-lab1/lab2-4.png)

## 3. Retrieving Long Documents

**12. How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill of Rights?**  
**Answer:** My browser sent `2` `GET` requests (including `favicon.ico`). Packet **`145`** contains the `GET` message for the Bill of Rights (`HTTP-wireshark-file3.html`).

![HTTP GET Request for Bill of Rights](/assets/images/wireshark-lab1/lab3-1.png)

**13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?**  
**Answer:** Packet number **`158`**, which returned `200 OK`.

![HTTP Response Packet 158](/assets/images/wireshark-lab1/lab3-2.png)

**14. What is the status code and phrase in the response?**  
**Answer:** Status code `200` and status phrase `OK` (`HTTP/1.1 200 OK`). I am able to see the Bill of Rights content in the response.

![HTTP 200 OK Status Code and Phrase](/assets/images/wireshark-lab1/lab3-3.png)

**15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?**  
**Answer:** `4` data-containing TCP segments were needed (`#152`, `#154`, `#156`, and `#158`).

![Reassembled TCP Segments](/assets/images/wireshark-lab1/lab3-4.png)

## 4. HTML Documents with Embedded Objects

**16. How many HTTP GET request messages did your browser send? To which Internet addresses were these GET requests sent?**  
**Answer:** My browser sent `3` `GET` requests. The Internet address they were sent to was `128.119.245.12`.

![HTTP GET Requests for Embedded Objects](/assets/images/wireshark-lab1/lab4-1.png)

**17. Can you tell whether your browser downloaded the two images serially, or whether they were downloaded from the two web sites in parallel? Explain.**  
**Answer:** The browser downloaded the two images serially. The first image downloaded was `person.png` (packet `105`), and the second image downloaded was `8E_cover_small.jpg` (packet `241`).

![Serial Image Downloads](/assets/images/wireshark-lab1/lab4-2.png)

## 5. HTTP Authentication

**18. What is the server's response (status code and phrase) in response to the initial HTTP GET message from your browser?**  
**Answer:** The server responded with `401 Unauthorized`.

![HTTP 401 Unauthorized Response](/assets/images/wireshark-lab1/lab5-1.png)

**19. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?**  
**Answer:** The browser included a new **`Authorization`** header field containing the username and password encoded in **Base64**. Because Base64 is an encoding scheme rather than encryption, any packet sniffer (such as Wireshark) can easily decode the credentials back into plain text.

![HTTP Authorization Header with Base64 Credentials](/assets/images/wireshark-lab1/lab5-2.png)