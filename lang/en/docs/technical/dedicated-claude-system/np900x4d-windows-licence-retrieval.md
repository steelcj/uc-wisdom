# Retrieving the Windows licence from the NP900X4D-A03CA

Version 0.1.0, 2026-11-28. Companion to the dedicated Claude node plan. It covers how to find out whether the Samsung NP900X4D-A03CA carries a Windows product key, how to read it from Linux or Windows, what the licence does and does not allow, and how to record it automatically when uc-controller onboards the laptop.

## Summary

You can almost certainly retrieve it, and you do not need to rush, as long as the laptop shipped with Windows 8.

Starting with Windows 8, manufacturers stopped printing unique keys on stickers and instead wrote each machine's key into its firmware. On a laptop like this one the key lives in the motherboard firmware, not on the SSD, so it survives the SSD swap, the Debian install and any number of rebuilds. You can read it from the running uc-node whenever you like.

If the laptop shipped with Windows 7 instead, there is no key in the firmware, and the only usable key is the one printed on the Certificate of Authenticity (COA) sticker.

Either way, the licence belongs to this laptop and cannot be moved to another machine.

## How the key is stored

### Windows 8 and later: OEM Activation 3.0

Microsoft introduced OEM Activation 3.0 (OA 3.0) as its product activation standard starting with Windows 8, replacing the OA 2.1 scheme used for Windows 7 <a id="cite-tomshardware-nd"></a>([Tom's Hardware, n.d.](#ref-tomshardware-nd)). Microsoft's factory documentation explains that the OA 3.0 tool links one Microsoft-issued product key to one computer, and that the factory tooling writes that key into the computer's firmware <a id="cite-microsoft-nd-a"></a>([Microsoft, n.d.-a](#ref-microsoft-nd-a)).

The firmware exposes the key to the operating system through an ACPI table. In SLP 2.x systems (Windows 7 era) the BIOS presents a SLIC table, while in SLP 3.0 systems it presents an MSDM table <a id="cite-wikipedia-nd"></a>([Wikipedia, n.d.](#ref-wikipedia-nd)). The MSDM (Microsoft Data Management) table holds some metadata followed by the product key itself <a id="cite-den-nd"></a>([Delimarsky, n.d.](#ref-den-nd)).

### Windows 7 and earlier: generic key plus COA sticker

Windows 7 era machines used a different arrangement. Manufacturers installed Windows with a generic OEM key shared across a whole product line, and the unique key for the individual machine was printed on the COA sticker. As a Dell community guide puts it, machines that shipped with XP, Vista or 7 have no MSDM table, because those versions relied on a generic key <a id="cite-dell-2013"></a>([Dell Community, 2013](#ref-dell-2013)). That is why reading the key out of a Windows 7 registry usually gives you the generic key, which is of little use for a clean reinstall.

### Which one this laptop has

The NP900X4D generation was sold in both Windows 7 and Windows 8 variants, so check rather than assume. The test in the next section answers it definitively: an MSDM table means a Windows 8 era firmware key; no MSDM table means you need the sticker.

## Reading the key from Linux

This works from a Debian live stick, from the installed uc-node, or over SSH from uc-controller.

### Check that the table exists

```bash
ls -l /sys/firmware/acpi/tables/MSDM
```

If the file is missing, there is no firmware key. Go to the COA sticker section.

### Read the key

The 25 character key, with its dashes, is the last 29 bytes of the table.

```bash
sudo tail -c 29 /sys/firmware/acpi/tables/MSDM; echo
```

An equivalent approach, also documented by Delimarsky, is to pull the printable strings out of the table and take the last one ([Delimarsky, n.d.](#ref-den-nd)):

```bash
sudo strings /sys/firmware/acpi/tables/MSDM | tail -1
```

The output has the form `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`. Root is required because the ACPI tables are readable only by root.

### Optional: inspect the whole table

If you want to see the header fields as well, `acpidump` and `iasl` from the `acpica-tools` package will dump and decode it:

```bash
sudo apt install acpica-tools
sudo acpidump -n MSDM -b
iasl -d msdm.dat
less msdm.dsl
```

## Reading the key from Windows

If the original Windows install still boots, this PowerShell command returns the firmware key, or nothing if there is none:

```powershell
(Get-CimInstance -ClassName SoftwareLicensingService).OA3xOriginalProductKey
```

The older form, `wmic path softwarelicensingservice get OA3xOriginalProductKey`, does the same thing ([Delimarsky, n.d.](#ref-den-nd)), but WMIC is deprecated on current Windows.

Do not rely on `slmgr /dli` or the key shown in Settings. Microsoft documents that since Windows 10 version 1703, the system does not always present the firmware key as the installed key, and may show a default product key instead, by design <a id="cite-microsoft-nd-c"></a>([Microsoft, n.d.-c](#ref-microsoft-nd-c)). Reading the firmware value directly avoids that confusion.

## When there is no firmware key

### Find the COA sticker

Look on the underside of the laptop and, on this model, under the battery if you remove it during the hardware upgrades. The sticker names the Windows edition and carries the 25 character key. Photograph it before the upgrade work, since these labels fade and scuff with age.

### What the sticker allows

The sticker key activates only the edition it names, on this laptop. A Windows 7 COA key is useful mainly for reinstalling Windows 7 on this machine, which is unlikely to be worth doing in 2026.

## What the licence allows

This section is general information, not legal advice. I am not a lawyer; for anything that matters, read the licence terms that came with the machine.

### It stays with this laptop

A preinstalled OEM licence has no transfer rights. Microsoft's own small business blog summarised it plainly: OEM Windows licences cannot be transferred and remain tied to the computer they shipped with <a id="cite-ligman-nd"></a>([Ligman, n.d.](#ref-ligman-nd)). A related Microsoft post explains that a licence only has transfer rights if its terms say so explicitly <a id="cite-microsoft-nd-b"></a>([Microsoft, n.d.-b](#ref-microsoft-nd-b)).

In practice that means the key cannot legitimately activate:

- the Windows 11 VM on flow, which already uses the ThinkPad's own OEM licence;
- a VM on any other host;
- a replacement laptop if this one dies.

### It does not make the laptop a Windows 11 machine

The i5-3317U is a third generation (Ivy Bridge) Core processor. Microsoft's published lists of Intel processors for Windows 11 describe the models that meet its minimum requirements for new devices <a id="cite-microsoft-nd-d"></a>([Microsoft, n.d.-d](#ref-microsoft-nd-d)), and third generation Core parts are well below the oldest generation on those lists. Windows 11 is therefore not a supported option on this hardware.

### Why it is still worth recording

- It documents that the laptop was legitimately licensed, which matters if you ever pass it on to another person with Windows reinstalled.
- It lets you return the laptop to Windows later, for example to run a Samsung firmware updater, without hunting for media and stickers.
- Recording it at onboarding is cheaper than reconstructing it years later.

## Recording the key with uc-controller

The simplest durable approach is a task in `00_discover` that runs on every node, records whether an MSDM table exists, and if so stores the key in OpenBao rather than in plain text inventory or git.

### Example tasks

This is a sketch to adapt to your role layout and OpenBao paths. It uses `no_log` so the key never appears in Ansible output or logs.

```yaml
- name: Check for a firmware Windows product key (ACPI MSDM)
  ansible.builtin.stat:
    path: /sys/firmware/acpi/tables/MSDM
  register: uc_msdm

- name: Read the firmware Windows product key
  ansible.builtin.command: tail -c 29 /sys/firmware/acpi/tables/MSDM
  become: true
  register: uc_msdm_key
  changed_when: false
  no_log: true
  when: uc_msdm.stat.exists

- name: Record presence of a firmware key as a fact
  ansible.builtin.set_fact:
    uc_windows_firmware_key_present: "{{ uc_msdm.stat.exists }}"

- name: Store the key in OpenBao
  community.hashi_vault.vault_write:
    url: "{{ uc_openbao_url }}"
    path: "secret/data/nodes/{{ inventory_hostname }}/windows-oem"
    data:
      data:
        product_key: "{{ uc_msdm_key.stdout | trim }}"
        source: "ACPI MSDM"
        recorded: "{{ ansible_date_time.iso8601 }}"
  delegate_to: localhost
  become: false
  no_log: true
  when: uc_msdm.stat.exists
```

OpenBao keeps HashiCorp Vault's API, so the `community.hashi_vault` collection is the usual way to write to it from Ansible. Check the mount path and KV version against your `uc_openbao` role.

### Where the record should live

| Item | Location | Reason |
| :- | :- | :- |
| Key value | OpenBao, per node path | It is a licence credential; keep it out of git and inventory |
| Key present, yes or no | Node facts or inventory | Harmless, useful for planning |
| COA sticker photo, if no MSDM | Private archive, not the public repo | Same sensitivity as the key |
| Edition shipped | Machine installation log | Context for any future reinstall |

## Checklist for this laptop

1. Before opening the case, photograph the underside and any stickers.
2. Boot a Debian live stick and run `ls -l /sys/firmware/acpi/tables/MSDM`.
3. If present, read the key with `sudo tail -c 29 /sys/firmware/acpi/tables/MSDM` and store it in OpenBao.
4. If absent, record the COA sticker key and edition instead.
5. Note the result in the machine installation log.
6. Add the `00_discover` tasks so future nodes are recorded automatically.

## References

<a id="ref-dell-2013"></a>
Dell Community. (2013, July 14). *Windows 7 SLP keys* [Online forum post]. Dell Technologies. https://www.dell.com/community/Windows-General-Wiki/Windows-7-SLP-Keys/ta-p/5190724
[Return to citation](#cite-dell-2013)

<a id="ref-den-nd"></a>
Delimarsky, D. (n.d.). *Windows activation* [Blog post]. den.dev. Retrieved November 28, 2026, from https://den.dev/blog/windows-activation/
[Return to citation](#cite-den-nd)

<a id="ref-ligman-nd"></a>
Ligman, E. (n.d.). *No, OEM Microsoft Windows licenses cannot be transferred to another PC* [Archived blog post]. Microsoft Learn. Retrieved November 28, 2026, from https://learn.microsoft.com/en-us/archive/blogs/mssmallbiz/no-oem-microsoft-windows-licenses-cannot-be-transferred-to-another-pc
[Return to citation](#cite-ligman-nd)

<a id="ref-microsoft-nd-a"></a>
Microsoft. (n.d.-a). *Using OA 3.0 on the factory floor*. Microsoft Learn. Retrieved November 28, 2026, from https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/oa3-using-on-factory-floor
[Return to citation](#cite-microsoft-nd-a)

<a id="ref-microsoft-nd-b"></a>
Microsoft. (n.d.-b). *Licensing basics: What are transfer rights?* [Archived blog post]. Microsoft Learn. Retrieved November 28, 2026, from https://learn.microsoft.com/en-us/archive/blogs/mssmallbiz/licensing-basics-what-are-transfer-rights
[Return to citation](#cite-microsoft-nd-b)

<a id="ref-microsoft-nd-c"></a>
Microsoft. (n.d.-c). *How to validate the OEM activation key in Windows 10*. Microsoft Learn. Retrieved November 28, 2026, from https://learn.microsoft.com/en-us/troubleshoot/windows-client/licensing-and-activation/validate-oem-activation-key
[Return to citation](#cite-microsoft-nd-c)

<a id="ref-microsoft-nd-d"></a>
Microsoft. (n.d.-d). *Windows 11 supported Intel processors*. Microsoft Learn. Retrieved November 28, 2026, from https://learn.microsoft.com/en-us/windows-hardware/design/minimum/supported/windows-11-supported-intel-processors
[Return to citation](#cite-microsoft-nd-d)

<a id="ref-tomshardware-nd"></a>
Tom's Hardware. (n.d.). *Windows 8 to feature new OEM activation method*. Retrieved November 28, 2026, from https://www.tomshardware.com/news/Windows-8-OEM-OA-3.0-Piracy-Genuine-Microsoft,16636.html
[Return to citation](#cite-tomshardware-nd)

<a id="ref-wikipedia-nd"></a>
Wikipedia. (n.d.). *System Locked Pre-installation*. Retrieved November 28, 2026, from https://en.wikipedia.org/wiki/System_Locked_Preinstallation
[Return to citation](#cite-wikipedia-nd)
