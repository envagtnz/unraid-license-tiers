# Is Unraid Worth It? What $49 Buys You, When the Free Alternative Is the Better Call, and Which Tier to Pick (Full Price Table)

Unraid is worth it if your drives are a mismatched pile and you plan to add one disk at a time. The Starter license costs **$49 once**, and no free NAS OS handles odd-sized drives as cleanly. It is not worth it if you already own a matched set of drives and want checksummed storage, because TrueNAS Community Edition does that for nothing.

The cost that decides the value is the one most write-ups skip. Starter and Unleashed include one year of updates. After that, staying on a supported release costs **$36 a year**, and what you're buying is security patches more than features. Lifetime at $249 removes that decision.

> **Quick recommendation.** A first box with up to six drives: buy **Starter at $49**. More than six drives in the case: **Unleashed at $109**. Only pick **Lifetime at $249** if you expect to keep paying for updates five years out. All three are one-time purchases, and the 30-day trial runs with full features and no device limit.
> 👉 [See the three Unraid license tiers and current prices](https://unraid.net/pricing?via=a68991)

## All three Unraid licenses, side by side

Unraid sold Basic, Plus and Pro keys until March 2024. Those are legacy keys, they keep lifetime updates, and they are no longer sold, so a new build chooses from three tiers.

| License | Array limit | Price (one-time) | Updates | Get it |
| --- | --- | --- | --- | --- |
| **Starter** | 6 storage devices, parity drives included | **$49** | 1 year included, then $36/yr optional | [Buy Starter for $49](https://unraid.net/pricing?via=a68991) |
| **Unleashed** | No license limit (the array itself caps at 30 devices: 28 data + 2 parity) | **$109** | 1 year included, then $36/yr optional | [Buy Unleashed for $109](https://unraid.net/pricing?via=a68991) |
| **Lifetime** | Same 30-device array cap | **$249** | Forever | [Buy Lifetime for $249](https://unraid.net/pricing?via=a68991) |

Pool limits differ too: Starter allows up to 6 named pools with 6 devices each, while Unleashed and Lifetime go to 34 pools and 200 devices per pool. If your plan includes a separate SSD cache pool alongside the array, check that line against your tier before choosing the cheapest one.

Two things apply to every tier. The array tops out at 30 storage devices no matter what you pay, so a 40-drive chassis means a second machine. And the trial is 30 days with no card required; Unraid lets you extend it by 15 days twice, which stretches evaluation to 60 days.

## How the array works, and why a drawer of odd drives is the whole point

Unraid does not stripe data across disks. Every data disk holds whole files in its own normal filesystem, and one or two dedicated parity disks store enough information to rebuild a failed drive bit by bit. Usable capacity is simply the sum of the data disks.

A worked example: a 4 TB drive, two 8 TB drives and a 12 TB drive, protected by a single 12 TB parity disk, gives you 20 TB of usable space. The only rule is that a parity disk must be at least as large as your biggest data disk. Swap in a 16 TB parity drive later and you can add the retired 12 TB disk as storage.

What that buys you in practice:

- **Mixed sizes are normal.** Buy whatever is on sale; there's no vdev to match.
- **Growth is one disk at a time.** Adding capacity is a physical install and a parity rebuild, not a pool rebuild.
- **Idle disks sleep.** Reading a file wakes only the disk holding it, so a 12-drive media server can sit with most platters stopped while 60 containers keep running.
- **A failure beyond parity is survivable.** With more dead disks than parity can cover, files on the surviving disks are still there and readable, because nothing was striped across them. You lose the array, not every file.

The compromises are structural as well. A file is read from one disk at one disk's speed, and every write has to update parity, so write throughput lags a striped pool. There are no checksums on the main array either: parity detects a dead drive, not silent bit rot. Unraid's cache pools can be formatted ZFS or Btrfs, and those do checksum, which is where the speed and the integrity checking live.

👉 [See what each license covers on Unraid's pricing page](https://unraid.net/pricing?via=a68991)

## What the $36 a year actually buys, and what happens if you skip it

Skip the annual extension and your server keeps running. What changes is which releases you can install. Unraid's own licensing documentation spells it out:

- You keep the license and can run your current version indefinitely.
- You stop receiving new features and major version upgrades.
- You keep getting patch releases within the minor version you lapsed on, for as long as that minor version is supported.
- Lime Technology supports the two most recent publicly released minor versions, including public betas and release candidates. When a third minor ships, the oldest drops to end-of-life.
- Once your minor version is EOL, you keep running it, but no security patches or bug fixes arrive until you extend the license and move to a supported version.

That last line is the real answer to "do I need the $36". On a box reachable from the internet, yes, budget it, because an unpatched NAS is an unpatched Linux server with your photos on it. On an isolated LAN box that never faces the outside, you can sit on the version you bought for years and lose very little.

## Which tier is worth it for your build

The tier question is mostly a drive count, then a time horizon. Five-year totals, assuming you extend updates every year after the included year:

| License | Year 1 | Years 2–5 | 5-year total |
| --- | --- | --- | --- |
| Starter | $49 | $36/yr | **$193** |
| Unleashed | $109 | $36/yr | **$253** |
| Lifetime | $249 | $0 | **$249** |

The rules that fall out of those numbers:

- **Six drives or fewer, including parity:** Starter. A 5-data-plus-1-parity build fits exactly. So does 4 data plus dual parity, and dual parity is the right call once your drives are large, since a rebuild stresses every remaining disk and a second failure with single parity takes the array with it.
- **Seven drives or more:** Unleashed, and there's no way around it. Paying $49 for a license that can't register your hardware is the one genuinely bad outcome here.
- **Unleashed and still running in year five:** Lifetime costs $4 less than Unleashed plus four extension years, and it stops the annual decision. If you plan to skip extensions, Unleashed stays far cheaper at $109 flat.
- **Starter long-term:** Lifetime overtakes Starter plus yearly extensions somewhere around year seven. Very few people plan a home server that far out.

👉 [Buy the Starter license for $49 and register up to six drives](https://unraid.net/pricing?via=a68991)

## Docker, VMs, and the one-box question

Community Applications is the reason a lot of people pay. It's a community-maintained catalog of Docker templates where installing Jellyfin, Immich, the *arr stack or a reverse proxy means filling in a form instead of writing a Compose file. Updates show in the same tab, and every listing links to a forum support thread. Underneath it's ordinary Docker, so anything not in the catalog can be added by hand with any image.

Virtualization is full KVM with GPU and USB controller passthrough, which is how the "NAS and gaming VM in one chassis" build happens. A cache pool of NVMe drives holds container data and VM disk images while the spinning array handles bulk files, and that split is what makes the box feel fast despite the array's write penalty.

If Docker and VMs are the main event rather than a bonus, price a dedicated hypervisor instead. Paying for a storage-first OS to run containers you could run anywhere is the weakest version of this purchase.

## When Unraid is the wrong buy

**You already own matched drives and care about bit rot.** TrueNAS Community Edition is free, and ZFS checksums data end to end, catches silent corruption, and gives you snapshots and replication as core features. Matched disks in a planned pool is exactly the case where ZFS's rigidity costs you nothing and its protection is worth a lot.

**You want VMs first.** A hypervisor built for virtualization does that job better; Unraid's VMs are a convenience, not the reason to choose it.

**The hardware is nearly worthless.** Spending $49 to license a $120 used tower is a strange trade, and free lightweight NAS options exist for exactly that job.

**You won't use the array.** If what you actually want is a Docker dashboard on a spare mini PC, the parity array, the mixed-drive flexibility and the spin-down behavior, which are the entire product, go unused. That's the case where the license fee is pure overhead.

## Unraid vs TrueNAS, short version

|  | Unraid | TrueNAS CE |
| --- | --- | --- |
| Storage model | Parity array, each disk independent | ZFS pools built from vdevs |
| Mixed drive sizes | Native strength | Awkward |
| Growing capacity | One disk at a time | RAIDZ expansion now works, but the vdev keeps its old parity ratio until data is rewritten |
| Silent corruption | Not detected on the main array | Checksummed end to end |
| Price | $49 / $109 / $249 one-time | Free |

The gap has narrowed. RAIDZ expansion killed the old "ZFS pools are frozen forever" objection, and TrueNAS moved its apps from Kubernetes to Docker, which made it far less painful to run services on. What hasn't changed: ZFS still wants RAM for ARC and rewards planning a pool before you buy disks, and Unraid still takes any drive you hand it.

## Five things to check before you pay

1. **Your parity drive is big enough.** It must match or exceed your largest data disk. Buying a 16 TB data drive with a 12 TB parity disk means the new drive becomes the parity disk and the old one joins the array as data.
2. **You counted parity against the tier.** Starter's six devices include parity drives, so dual parity plus five data disks is seven devices and requires Unleashed.
3. **You know your update plan.** One year is included with Starter and Unleashed. Add $36 a year afterwards if the machine touches the internet.
4. **You know how the license moves.** The license transfers to new hardware, first transfer at any time, then once every 12 months through the automated system. Since 7.3 you can also boot from an internal NVMe or SSD with licensing tied to the motherboard's TPM instead of a USB stick, which removes the old "dead flash drive, dead license" worry.
5. **You're not a legacy key holder rebuying.** Basic, Plus and Pro keys from before March 2024 keep lifetime updates. Check what you own before spending anything.

👉 [Start the 30-day trial on the pricing page before you pay](https://unraid.net/pricing?via=a68991)

## FAQ

### Can I run Unraid without paying?

For 30 days, with full functionality and no storage device limit, and no card required. You can extend twice by 15 days, so 60 days total. When the trial ends the array stops until you buy a key.

### Do I have to pay $36 every year?

No. The license is perpetual and the server keeps working. You give up new features, and eventually security patches once your minor version reaches end of life. The $36 restores access to supported releases.

### Is Starter enough for a six-bay NAS?

Yes for five data drives plus one parity drive. No if you want dual parity with five data drives, because the parity disks count toward the six.

### Is Unraid worth it for a Plex or Jellyfin server?

It's one of the better fits. The app catalog installs the media server from a template, idle disks stay asleep when nobody is streaming, and a cache pool keeps metadata and transcodes off the array. Transcoding performance depends on your CPU or GPU, not the OS.

### Can I move the license to a new server?

Yes. The first transfer can happen at any time, later ones once every 12 months through the automated system.

## The decision rule

Buy Unraid when your storage grows the way home labs actually grow: a 4 TB drive today, a 12 TB on sale next year, one bay at a time. Start with Starter at $49 unless the drive count is already past six, and treat the $36 annual extension as a security line item rather than an upgrade you can skip indefinitely.

Buy something else when your drives arrived as a matched set and the data on them is irreplaceable. Free ZFS protection beats a $49 convenience fee in that trade every time.

Before you order, do two things: count every drive in the case, parity included, against the tier, and confirm your parity disk is at least as large as your biggest data drive. Those two numbers decide whether the license you're about to buy actually fits the machine you're building.

👉 [Compare Starter, Unleashed and Lifetime, then buy the tier your drive count needs](https://unraid.net/pricing?via=a68991)
