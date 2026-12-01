# Sourcing and verifying a Windows 8.1 ISO for the NP900X4D-A03CA

Version 0.1.0, 2026-11-28. Companion to the dedicated Claude node plan and the Windows licence retrieval document. It covers where a genuine Windows 8.1 installation image can still be found, the published checksums for the image that matches this laptop, how to verify a download on Linux before installing, and how to install it for the one job it is needed for here: running Samsung's BIOS updater.

## Use this

* https://ntriver.org/drive?en_windows_8.1_with_update_x64_dvd_6051480.iso

Download links are valid for 6 hours and may be IP-specific.

### en_windows_8.1_with_update_x64_dvd_6051480.iso

**File Size:** 4.02 GB (4,320,526,336 bytes)

**SHA-256:** `d8333cf427eb3318ff6ab755eb1dd9d433f0e2ae43745312c1cd23e83ca1ce51`

```bash
https://ntriver.org/drive?en_windows_8.1_with_update_x64_dvd_6051480.iso
```



## Summary

Use Windows 8.1, not Windows 8. The laptop carries a Windows 8 firmware key, and a Windows 8.1 retail image will normally read that key from firmware and activate without you typing anything. Windows 8.1 is the free update to Windows 8, and it is the only version for which an all-in-one, fully updated official image exists.

Microsoft no longer offers the image for download, so you will most likely get it from a third party. That is acceptable only if the file you get is bit-for-bit identical to Microsoft's original, which you prove by checking its size and several hashes against values published by independent sources. This document gives those values for the recommended image.

The target image is:

| Property | Value |
| :- | :- |
| Microsoft subscription file name | `en_windows_8.1_with_update_x64_dvd_6051480.iso` |
| Public download file name | `Win8.1_English_x64.iso` (same file, different name) |
| Content | Windows 8.1 with Update 3 (November 2014 rollup), multiple editions, 64-bit, English |
| Size | 4,320,526,336 bytes |
| SHA-1 | `a8b5df0b0816280ae18017bc4b119c77b6c6eb79` |
| SHA-256 | `d8333cf427eb3318ff6ab755eb1dd9d433f0e2ae43745312c1cd23e83ca1ce51` |
| MD5 | `e0d4594e56c0545d379340e0db9519a5` |

## Why Windows 8.1 and this image

### The firmware key selects the edition

The laptop's key is stored in its ACPI MSDM table, as described in the licence retrieval document. A multiple editions image contains both Windows 8.1 and Windows 8.1 Pro; Setup reads the firmware key and installs the edition that key belongs to. A single edition or Pro-only image may refuse the key or install the wrong edition, which is why the multiple editions image is the right choice.

### The same file under two names

The image Microsoft once served to the public as `Win8.1_English_x64.iso` and the image it served to MSDN subscribers as `en_windows_8.1_with_update_x64_dvd_6051480.iso` are the same file. A user who downloaded `Win8.1_English_x64.iso` from Microsoft's public download page reported an MD5 of `e0d4594e56c0545d379340e0db9519a5` and a size of 4,320,526,336 bytes <a id="cite-eightforums-nd"></a>([Eight Forums, n.d.](#ref-eightforums-nd)). Those are exactly the MD5 and size listed for the MSDN file <a id="cite-rgadguard-nd-a"></a>([rg-adguard, n.d.-a](#ref-rgadguard-nd-a)). So either file name is fine, as long as the hashes match.

### Why not Windows 8

Windows 8 itself reached end of support well before 8.1 did, and its original images predate years of fixes. There is no reason to install it; the Windows 8 key is valid for 8.1.

## Where to look for the image

Try these in order. The first two give you a file from Microsoft's own servers or subscription system; the rest are third-party copies that must be verified.

### Microsoft's own download page, probably gone

Microsoft used to host Windows 8.1 images at `microsoft.com/software-download/windows8ISO`. Users noticed by 2024 that the page offering Windows 7 and 8.1 images had been withdrawn, leaving only Windows 10 and 11 <a id="cite-microsoftqa-2024"></a>([Microsoft Q&A, 2024](#ref-microsoftqa-2024)), and a 2026 guide reports that the old URL now returns a 404 error <a id="cite-itechguides-nd"></a>([iTechGuides, n.d.](#ref-itechguides-nd)). Worth one click, no more.

### Rufus or Fido, may still work

Rufus, the open source USB tool, can download retail Windows 8.1, 10 and 11 ISO images directly from Microsoft's servers through its built-in Fido script <a id="cite-wikipedia-nd"></a>([Wikipedia, n.d.](#ref-wikipedia-nd)). Fido is also available on its own as a PowerShell script, and its developer released version 1.70 in March 2026 with a workaround for recent Microsoft download restrictions <a id="cite-comss-2026"></a>([Comss.ru, 2026](#ref-comss-2026)). Whether the Windows 8.1 option still resolves to a live Microsoft link changes from time to time; if it does, this is the best source available. Run Fido from the Windows 11 VM on flow, then verify the result anyway.

### A Visual Studio subscription, if you have one

Subscribers can still download Windows 8.1 images from `my.visualstudio.com` under Downloads <a id="cite-msftcommunity-2025"></a>([Microsoft Tech Community, 2025](#ref-msftcommunity-2025)). If you or a client holds a subscription, this is a direct Microsoft source.

### The Internet Archive and other mirrors, verify first

Copies of the public `Win8.1_English_x64.iso` are hosted on archive.org. Pureinfotech's 2026 guide points to this option but notes it should be used at your own risk because the file does not come from Microsoft's servers <a id="cite-huculak-2026a"></a>([Huculak, 2026a](#ref-huculak-2026a)). Search archive.org for `Win8.1_English_x64` or `en_windows_8.1_with_update_x64_dvd_6051480`, prefer an item whose description lists the hashes above, and treat any copy as untrusted until it passes every check in the next section.

### What to avoid

- Any file whose name suggests modification: "lite", "activated", "pre-activated", "all in one", "AIO", "x64 x86", "with drivers".
- Download sites that wrap the ISO in an installer or downloader executable.
- Torrents with no published hashes. A torrent is fine as a transport only if the finished file matches the hashes.

## Published checksums

### Primary image

These values come from independent catalogues of Microsoft's MSDN file listings. The SHA-1 appears in several of them; the SHA-256 appears in one; the MD5 and size are also confirmed by a user who downloaded the public file directly from Microsoft.

| Hash | Value | Sources |
| :- | :- | :- |
| SHA-1 | `a8b5df0b0816280ae18017bc4b119c77b6c6eb79` | HeiDoc's dump of the MSDN listing <a id="cite-heidoc-nd"></a>([HeiDoc, n.d.](#ref-heidoc-nd)), the winsha1 catalogue <a id="cite-winsha1-nd"></a>([winsha1, n.d.](#ref-winsha1-nd)), dnhash <a id="cite-dnhash-nd"></a>([dnhash, n.d.](#ref-dnhash-nd)), rg-adguard ([rg-adguard, n.d.-a](#ref-rgadguard-nd-a)) |
| SHA-256 | `d8333cf427eb3318ff6ab755eb1dd9d433f0e2ae43745312c1cd23e83ca1ce51` | rg-adguard ([rg-adguard, n.d.-a](#ref-rgadguard-nd-a)) |
| MD5 | `e0d4594e56c0545d379340e0db9519a5` | rg-adguard ([rg-adguard, n.d.-a](#ref-rgadguard-nd-a)), Eight Forums user report ([Eight Forums, n.d.](#ref-eightforums-nd)) |
| Size | 4,320,526,336 bytes | rg-adguard ([rg-adguard, n.d.-a](#ref-rgadguard-nd-a)), Eight Forums user report ([Eight Forums, n.d.](#ref-eightforums-nd)) |

HeiDoc's listing also records the file's MSDN release date as 2014-12-15 and its size as 4120 MB ([HeiDoc, n.d.](#ref-heidoc-nd)), which is consistent with the byte count above.

### Alternative: single language image

If what you find is `Win8.1_SingleLang_English_x64.iso` instead, it is a different, single language build of the same release. rg-adguard lists it at 4,199,077,888 bytes with SHA-1 `2a37359ea12e43bc3f41004d67904f2da77948dd` and SHA-256 `28bb2fcf46db2b8c31a0ada8e405d71170ee3cbe5772fdd2da64b6500be93097` <a id="cite-rgadguard-nd-b"></a>([rg-adguard, n.d.-b](#ref-rgadguard-nd-b)). Only one catalogue lists these values in this document's sources, so prefer the primary image.

### How much to trust these values

None of these catalogues is Microsoft. Their value comes from agreement: several unrelated sites, built at different times, list the same SHA-1 for the same file name, and a user's direct download from Microsoft matches the MD5 and size. SHA-1 and MD5 are no longer collision resistant on their own, but forging a file that matches the exact size, SHA-1, SHA-256 and MD5 at once is not a practical attack. Check all four.

## Verify the download on Linux

Do this on flow, in a directory of its own, before writing the image to any USB stick.

### Check size and hashes

```bash
mkdir -p ~/iso/windows/8.1 && cd ~/iso/windows/8.1
# move the downloaded file here, then:
stat -c '%s %n' Win8.1_English_x64.iso
sha256sum Win8.1_English_x64.iso
sha1sum   Win8.1_English_x64.iso
md5sum    Win8.1_English_x64.iso
```

Expected output:

```text
4320526336 Win8.1_English_x64.iso
d8333cf427eb3318ff6ab755eb1dd9d433f0e2ae43745312c1cd23e83ca1ce51  Win8.1_English_x64.iso
a8b5df0b0816280ae18017bc4b119c77b6c6eb79  Win8.1_English_x64.iso
e0d4594e56c0545d379340e0db9519a5  Win8.1_English_x64.iso
```

### Let the shell compare for you

Save the expected values once and check against them, which avoids misreading a long hash by eye.

```bash
cat > Win8.1_English_x64.iso.sha256 <<'EOF'
d8333cf427eb3318ff6ab755eb1dd9d433f0e2ae43745312c1cd23e83ca1ce51  Win8.1_English_x64.iso
EOF
cat > Win8.1_English_x64.iso.sha1 <<'EOF'
a8b5df0b0816280ae18017bc4b119c77b6c6eb79  Win8.1_English_x64.iso
EOF
sha256sum -c Win8.1_English_x64.iso.sha256
sha1sum   -c Win8.1_English_x64.iso.sha1
```

Both lines must report `OK`. If the file uses the MSDN name, change the file name in the commands and in the two checksum files.

### Optional: check Microsoft's signature on Setup

As a further check, mount the image read-only and confirm the Setup program carries a valid Microsoft Authenticode signature. On Debian, `osslsigncode` does this:

```bash
sudo apt install osslsigncode
sudo mount -o loop,ro Win8.1_English_x64.iso /mnt
osslsigncode verify -in /mnt/setup.exe
sudo umount /mnt
```

A genuine image reports a signature chaining to Microsoft. This does not replace the hash checks, since an altered image could keep the original `setup.exe`, but a failure here is a definite rejection.

### Record the result

Keep the checksum files next to the ISO in `~/iso/windows/8.1/`, and note the source URL, date, and the four verified values in your machine installation log.

## Install for the BIOS update

### Prepare the media

Your uc-ventoy stick already boots Windows ISOs; Pureinfotech lists Ventoy alongside Rufus as a way to create Windows 8.1 installation media <a id="cite-huculak-2026b"></a>([Huculak, 2026b](#ref-huculak-2026b)). Copy the verified ISO onto the stick. Ventoy boots it directly, so no separate stick is needed.

### Install on the old SSD

1. Complete the hardware upgrades first, but install Windows on the **original 128 GB mSATA SSD**, not the new one.
2. Leave the laptop **disconnected from the network** during and after installation. Windows 8.1 receives no security updates.
3. Boot the Ventoy stick, choose the Windows 8.1 ISO, and install. Setup should not ask for a product key, because it reads the firmware key. If it does ask, the edition on the image does not match the firmware key; recheck that you are using the multiple editions image.
4. Copy Samsung's BIOS updater for the NP900X4D-A03CA onto a USB stick from Samsung's support page, run it in Windows on AC power, and let it finish without interruption.
5. Shut down, swap the new SSD back in, and keep the Windows SSD in a drawer, labelled, as your recovery option.

Activation is not needed to run a firmware updater. If activation fails for any reason, carry on; it does not affect the BIOS update.

## Checklist

1. Try Rufus or Fido from the Windows 11 VM on flow; otherwise use a Visual Studio subscription or an archive.org copy.
2. Move the file to `~/iso/windows/8.1/` on flow.
3. Confirm size, SHA-256, SHA-1 and MD5 all match.
4. Optionally verify the `setup.exe` signature.
5. Record source and hashes in the machine installation log.
6. Copy the ISO to the uc-ventoy stick.
7. Install on the original SSD, offline, and run the Samsung BIOS updater.
8. Swap back to the new SSD and continue with the raw node install.

## References

<a id="ref-comss-2026"></a>
Comss.ru. (2026, March 30). *Fido* [Software listing, in Russian]. https://www.comss.ru/page.php?id=6730
[Return to citation](#cite-comss-2026)

<a id="ref-dnhash-nd"></a>
dnhash. (n.d.). *Windows 8.1 with Update (multiple editions) (x64), DVD (English)*. Retrieved November 28, 2026, from https://dnhash.net/files/62204
[Return to citation](#cite-dnhash-nd)

<a id="ref-eightforums-nd"></a>
Eight Forums. (n.d.). *New install, questions about ISO file and keys* [Online forum thread]. Retrieved November 28, 2026, from https://www.eightforums.com/threads/new-install-questions-about-iso-file-and-keys.79133/
[Return to citation](#cite-eightforums-nd)

<a id="ref-heidoc-nd"></a>
HeiDoc. (n.d.). *Windows 8.1 with Update (multiple editions) (x64), DVD (English)* [MSDN listing dump]. Retrieved November 28, 2026, from https://www.heidoc.net/php/myvsdump_details.php?id=P1503F62204Ax64Len
[Return to citation](#cite-heidoc-nd)

<a id="ref-huculak-2026a"></a>
Huculak, M. (2026a). *How to download official ISO file of Windows 8.1*. Pureinfotech. https://pureinfotech.com/download-windows-8-1-preview-iso
[Return to citation](#cite-huculak-2026a)

<a id="ref-huculak-2026b"></a>
Huculak, M. (2026b, January 3). *3 ways to create USB bootable media to install Windows 8.1*. Pureinfotech. https://pureinfotech.com/create-windows-81-installation-media-recover-system
[Return to citation](#cite-huculak-2026b)

<a id="ref-itechguides-nd"></a>
iTechGuides. (n.d.). *What happened to the Windows 8.1 Media Creation Tool?* Retrieved November 28, 2026, from https://www.itechguides.com/?p=328595
[Return to citation](#cite-itechguides-nd)

<a id="ref-msftcommunity-2025"></a>
Microsoft Tech Community. (2025, September 17). *Windows 8.1 ISO download for 64 and 32 bit* [Online forum discussion]. https://techcommunity.microsoft.com/discussions/windowsinsiderprogram/windows-8-1-iso-download-for-64-and-32-bit/4454650
[Return to citation](#cite-msftcommunity-2025)

<a id="ref-microsoftqa-2024"></a>
Microsoft Q&A. (2024, June 15). *Why is the page to download Windows 7 and 8.1 no longer available?* [Online forum question]. https://learn.microsoft.com/en-us/answers/questions/1696638/why-is-the-page-to-download-windows-7-and-8-1-no-l
[Return to citation](#cite-microsoftqa-2024)

<a id="ref-rgadguard-nd-a"></a>
rg-adguard. (n.d.-a). *en_windows_8.1_with_update_x64_dvd_6051480.iso* [List of files by Microsoft]. Retrieved November 28, 2026, from https://files.rg-adguard.net/file/feeb8cae-fb0b-42b9-6f69-50c71f0e5415
[Return to citation](#cite-rgadguard-nd-a)

<a id="ref-rgadguard-nd-b"></a>
rg-adguard. (n.d.-b). *Win8.1_SingleLang_English_x64.iso* [List of files by Microsoft]. Retrieved November 28, 2026, from https://files.rg-adguard.net/file/73a0adee-179b-6030-b481-e32d4bb34dd7
[Return to citation](#cite-rgadguard-nd-b)

<a id="ref-wikipedia-nd"></a>
Wikipedia. (n.d.). *Rufus (software)*. Retrieved November 28, 2026, from https://en.wikipedia.org/wiki/Rufus_(software)
[Return to citation](#cite-wikipedia-nd)

<a id="ref-winsha1-nd"></a>
winsha1. (n.d.). *All SHA1 signatures for Windows 8 installation DVDs*. Retrieved November 28, 2026, from https://winsha1.yooneed.one/win8en.html
[Return to citation](#cite-winsha1-nd)
