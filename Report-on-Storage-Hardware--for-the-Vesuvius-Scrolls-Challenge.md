# Introduction
The Vesuvius Scrolls Challenge presents a unique and difficult set of circumstances for consumer hardware storage, TB's of capacity, but accessing that data can still be latency sensitive. 

Visualising the data with Volume Cartographer or Khartes, especially when moving from cached to non-cached pieces of the scroll can add significant lag, especially if the data isn't on a fast storage device, adding friction to the experience and reducing productivity. Additionally automated code that may need to cycle through RAM the entire scroll volume, as some data transformations or auto-segmentation pipelines will probably need to do, will put the drive through enormous read & write pressure. Without proper cooling, this could lead to thermal throttling, and decreased performance. Thus instead of just compute being a bottleneck, even a fast SSD could be slowing down the process significantly. 

This guide will go through my experience trying to source large, performant storage options for the Vesuvius Scrolls challenge, my testing of the hardware I have, and the research I did into even better solutions, some of which I will be receiving components for in the coming weeks. I will then add those to the report as well once received and tested. 

# How fast is fast enough?
I think aiming for 10 Gbps reads will provide a comfortable user experience for most visualisation workload for the Vesuvius Scroll Challenge, as the larger volume slices from the scroll scans are around ~250MB. 10 Gbps could serve a full, unchunked slice to RAM in ~0.2 seconds. Though this isn't quite sub-perceptual which would require < ~0.05 seconds, getting that 40 Gbps real world rate is difficult due to many confounding factors & bottlenecks. Though faster is better, and achievable in some circumstances. 

The issue here is that if you are using an average HDD operating at ~150MB/s, serving the same 250MB frame would take ~1.66 seconds, long enough to be quite annoying. This would also make switching through images without caching annoying. Even internal SATA SSD's operating around ~500MB/s would take ~0.5s to switch, adding unnecessary friction to the user experience.

Now Caching & Chunking data can preload data into RAM or require less data be requested, but even here faster speeds will mean less time spent waiting for the cache to populate on startup or when you exit the cached region, and the chunks can be served faster, perhaps even under that perceptual limit of ~0.05 seconds which is the ideal situation. 

In terms of getting the data into RAM or VRAm for auto segmentation, just copying files between drives or other full scroll workloads, the faster the better so more time can be spent on the computation or elsewhere instead of getting the data to where it needs to be.

Due to the technology standards as they are today, 10 Gbps, 20 Gbps, or 40 Gbps are decent thresholds to aim for with external connections, though internal connections may be able to serve data faster. Though faster is better, if you have some bottleneck you are unable to address, buying more expensive 40Gbps+ pieces may be unnecessary.

## An important Note on bits & Bytes
Though bits & Bytes are a fundamental topic taught early on in most computer science, and you may be tempted to skip this section if already familiar, I want to take this opportunity to clear up some things that confused me. This will be the secret side of bits & Bytes that they didn't teach me in class. Ideally you will no longer get confused about why some GigaBytes are different than others, or why the data transfer hardware you bought is 8x slower than you thought it was. 

A brief explanation of bits, bytes and prefixes will be followed by a couple important clarifications. 

(Non-quantum) Computers use bits to store information, an electrical charge representing a 0 or 1. This lends itself to using [base-2](https://www.purplemath.com/modules/numbbase.htm) (binary) numbers, instead of the familiar base-10 (decimal) system. Below is a chart showing base-2 to base-10 conversions.

<img width=300 alt="binary to base 10 numbers" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/ff640983-2282-474d-a754-65951dc5eaa1>

Additionally, a Byte or 8 bits, has become a standard size to store more interesting data than 0 or 1, such as a character eg 'a' or a small integer (0-255), as 8 bits can only count up to 255 from 0 in base-2. These bits & Bytes make up the fundamental and smallest pieces of our data, and are used to build up larger, more intricate data representations, including the Vesuvius Scroll image data. Since bits & Bytes store so little information, we add prefixes to them so we don't have to say our Vesuvius Scroll volume is 1080000000 bits or 135000000 Bytes large, instead we denote it as 135 MB. As shown below these prefixes, most commonly, kilo, mega, giga and tera simply multiply the number by a factor of 1000x as compared to the previous one before.

<img width=300 alt="data prefixes" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/70f64b96-6c62-42db-8cc7-7017956b3ed3>

So 1000 Bytes make 1 KB and 1000 KB make 1 GB and so on. (Note that these prefixes go lower, and higher than those I showed you, these are just the most common, but you may soon come across micro-meter, or µm when looking at the voxel scan resolution of the CT scan data. A µm is 1e-6 meters, or 0.000001 meters. I usually just use um as figuring out how to type µ is annoying, but I went to the effort for this doc)

**But here is the first potential point of confusion.** 1 Gb is not equal to 1 GB, as the Gb (should) denote a Giga-bit, well the GB denotes a Giga-Byte. Thus 1 GB is 8x larger than a Gb. You will notice that many internet and other transfer rates are given in Mb or Gb per second (Mbps or Mb/s), not in MB or GB per second as that allows them to advertise higher numbers. Make sure you aren't buying a piece of equipment thinking it will handle 40 GB/s, when it is only capable of 40Gb/s.

**But there is yet another important point of confusion!** Even 1 GB may not equal another 1 GB!? This is more common in storage devices as they advertise capacities in GB or TB etc, not Gb or Tb, as most file sizes are reported in Bytes, so they wouldn't get away with it for long. Transfer speeds get away with bits as fewer people really know how long something should take and it can make nicer numbers than Bytes in that domain (0.125 GB/s connection anyone?). So storage device companies needed to be sneakier to advertise higher numbers. 

If you ever wondered why you bought a 1TB storage drive and plugged it in and Windows or Linux reported it as lower capacity, only 900 something GB? This is because the manufacturer reports the size in base-10 Giga's or Terra's, so in the case of a 1 TerraByte drive, they mean 1TB x 1000 (to GB) x 1000 (to MB) x 1000(to KB) x 1000 (to Bytes) = 1,000,000,000,000 or 1x10^12 Bytes. 

But I haven't told you about base-2 prefixes yet, they are denoted very similarly, but are different, you may see where this is going now. As shown in the slightly more complex table below, base-10 prefixes are 10 to the power of 3, 6, 9, 12 etc, so going up by 1000x each time. While the base-2 prefixes are 2 to the power of 10, 20, 30, 40, or going up by 1024x each time.

<img width=300 alt="base-2 vs base-10 prefixes" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/d1e79daa-4295-40a2-9287-f46eb7c79533>

So by the IEC standard, a base-2 to prefix should be MiB, GiB, TiB etc instead of MB, GB, TB, but the JEDEC standard uses MB, GB, TB, the exact same as base-10. This may or may not be capable of causing some confusion... This is especially ironic as the stated goal of the standard is to not cause confusion, so they picked the exact same prefixes as the base-10, or metric system (SI), but mean different things. Adding the i does differentiate, but I didn't know what the i meant until I dug into this, and assumed it was just the writer being verbose. 

So what's going on with the smaller than expected 1TB drive is, Windows and Linux report drive sizes and file sizes in TiB, or GiB, which actually contain more bits. So one TiB is 1 (TiB) x 1024 (to GiB) x 1024 (to MiB) x 1024 (to KiB) x 1024 (to Bytes) = 2^40 or 1,099,511,627,776 Bytes, not the 1,000,000,000,000 Bytes the drive actually has. 

Note that the remote data hosting server at dl.ash2txt.org reports the file sizes as 96M etc, but what they actually mean is 96 MiB. But Apple and APFS file systems, what I used to create the Vesuvius Data Handbook, report drive and file sizes in base-10. This means the drive size you buy matches up with what the file system reports, but then the file sizes are reported as larger than on Windows or Linux as both have the same number of actual bits at the end of the day, it's just a difference in how you prefix them. 

Hopefully this clears up these confusing points Gb vs Gb and of base-2 and base-10 prefix's, and why some GB's are not the same as other GB's, so you don't trip up and get confused like I did when doing this research. Now to the good stuff.

# Part 1: How to identify your available data input connections
This section is in essence, about how to find your bottleneck in your data transfer process, and either alleviate it, or work with it, making sure anything else you buy doesnt become a new, lower bottleneck.

The first thing you need to do when trying to add additional hardware storage space, is figure out how you will connect it to your computer. There are two general categories here: internal connections that are on the motherboard, and external connections that go through external ports.

If you can use internal connections, they will almost always be a faster, more reliable choice, though they are generally harder to access than external connections and have less portability between systems.

# Internal Connections
Internal connections put the fewest sources of slowdowns between the storage and RAM, where you need the data to end up.  But note that even here the difference between theoretical speed and real world speed will be noticeable. If you do have access to your motherboard, such as a desktop tower that you can open the side panel on, you should first check if you can use a PCIe slot for data transfer.

## PCIe slots 
PCIe (Peripheral Component Interconnect Express) slots are directly on your motherboard and look like this: 

<img width=600 alt="PCIe slot picture" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/39b39074-d524-4d99-ae44-9d0736be2dc7>

They come in a few important varieties and generations that determine their potential speed. PCIe slots are usually denoted PCIe3 x4 or PCIe4 x16 etc. The first number after PCIe is telling you the generation of the PCIe slot, or speed per lane, and the next number, the x1, x2, x4, x8, or x16 is telling you how many lanes the slot has. Below is a chart of the current PCIe generation speeds with 1,2 and 4 lanes.

<img width=600 alt="PCIe Speeds" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/c7a87345-bd76-46d1-baf6-cfb3f78f6d73>

Something to note is that some PCIe slots can look like a x16 slot, but actually only have 8, or fewer lanes, so be sure to check the spec sheet, or the note on the motherboard itself to get the actual lane count. This is done so that x16 devices can still be installed, but operate at half, or less, of their advertised speed, not to trick you. Also note that putting a x4 device in a x8 or x16 slot will not improve performance, as a x4 device is only capable of using 4 lanes.

Usually x16 slots are reserved for a GPU as they need fastest access, and most consumer motherboards only have 1 or maybe 2 x16 slots. M.2 SSD's, a common storage option choice, though in a different form factor and with a different connector, also use the PCIe technology. M.2's are also be listed as 3rd, 4th, or even 5th generation, but the M.2 slot is limited to maximum (and almost always) 4 lanes. This is because it is hard to get SSD technology that can saturate, or effectively use more than 4 slots, though as we will see, not impossible (though expensive). Below is an example of an M.2 slot on a motherboard.

<img width=700 alt="M.2 slot example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/bdfbde49-70b9-493b-8731-30f7ac07fbaf>

Thus if you inspect your motherboard, or ideally check its spec sheet and you discover you have a free M.2 slot, or an occupied one that could be upgraded in capacity, that is the easiest path (though changing your OS boot drive, if that SSD has your OS on it, is a bit of extra work). We will talk later about M.2 SSD's advantages and limitations.  If you have an unoccupied PCIe slot, you can use that as well, as the storage form factors we will discuss (including M.2) are possible to turn into PCIe compatible devices with fairly affordable adapter cards. 

So if you have an internal port and don't want the portability of external ports, or the knowledge of the different types and standards, you can skip to the [storage device discussion](#part-2-storage-devices).

# External Ports
If you inspected your motherboard and didn't find any free M.2 or PCIe slots, or your motherboard is simply un-accessible as you are using a laptop or pre-built, unopenable solution, or you want to be able to transfer the data around and use it on different machines, external ports are the next best option. 

To use, and maximize, an external port, you will need to identify which ports are available on your computer, what standard they are, then get a cable for that standard, an appropriate storage device, and an enclosure of some description for the storage device, none of which introduce a new bottleneck into the data flow. We will go through each of these steps.

## Identifying Ports
There are three major types of data transfer ports you might have. Ethernet, USB-A and USB-C/Thunderbolt, each with their own different standards and various speeds. 

## Ethernet
Ethernet most commonly used in consumer settings to plug into a router to get 'better', but actually just more reliable, internet connections looks like this: 

<img width=400 alt="ethernet port & cable" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/15c7057b-c7ec-4b18-b403-7d1d94b0bccd>

Ethernet is usually at 1, 2.5, 5 or 10 Gbps speeds in consumer settings, making it a bit slower than ideal for our intended use case, unless at a fully saturated 10Gbps connection. The issue is, the outputting device needs a 10Gbps port, and the incoming device as well, and both need chipsets that can support that rate. The cable also needs to support that speed, but the most common cat6 standard ethernet cables are capable of 10Gbps, you can also easily find cat8 ethernet cables rated for 40Gbps, though the ports are usually a limitation. Ethernet speeds can be denoted with 10Gbe (10 Giga bit ethernet). The base technology can go up to 30, 50 or even 100 Gbps speeds, but these are never seen in consumer ports, cables or enclosure products as they require expensive enterprise level equipment to achieve and utilise, mostly seen in dedicated data servers.

One unique advantage to ethernet is that the cables can be quite long, long enough to run throughout your house if you want a central device to be wired in from another room. The USB and Thunderbolt standard cables can only be 1-5 meters long at most.

## USB-A
USB-A or typically just USB, is a very common connector looking like this: 

<img width=400 alt="USB-A port and connector" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/e7397111-5ab3-4b24-a866-2bf86fc6d998>

The issue here is that there are many different standards underlying the same port, so you need to identify which type of USB ports you have. Some computers will have them labelled as to which generation they are, but you may need to find the spec sheet for your motherboard or laptop and see which kind it is. Below is the different USB versions and their speed, but note that USB 4 switched from the USB-A port shown above to the USB-C port, which we will discuss later.

<img width=600 alt="USB standards" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a703121c-9dc7-4e19-8acf-2dfe50fee5ae)>

Here we can see USB 3.2 can deliver 5, 10 or 20 Gbps depending on which 3.2 generation you have, and can go by different names! So making sure you know exactly which port you have is important. 

## USB-C & Thunderbolt
The physical USB-C port can once again have many different underlying technologies defining its performance. The physical port looks like this: 

<img width=350 alt="USB-C port example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/ae6d50b0-01d9-4a45-8017-40a7c68a73ef>

The underlying technologies using the USB-C port are USB 4 and Thunderbolt. 
As seen in the table in the USB section above, USB 4 has two standards with different speeds, a 20Gbps and a 40 Gbps standard. 

<img width="400" alt="USB4" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/d25d88fb-d246-4c8c-b956-b32475c2916d">

The Thunderbolt standard also has different generations, but only 3 & 4 use the USB-C port:

<img width=400 alt="Thunderbolt standards" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/c47b43fb-1579-4ba5-b8b2-3ee36a9c9657>

Both Thunderbolt 3 & 4 both advertise 40 Gbps speeds, but there is a crucial difference between them. The 40 Gbps is the maximum speed, but the Thunderbolt 3 standard only guarantees a minimum speed of 16Gbps, while the Thunderbolt 4 standard doubles that to 32 Gbps. So cables and devices that are NOT JUST Thunderbolt 4 compatible, but are actually at the Thunderbolt 4 standard will provide better real world speeds. For interest the USB4 standard should guarantee 20Gbps for this part of the connection

Note that 'USB-C', USB4, Thunderbolt 3 & 4 should all be cross compatible with each other and many USB4 and Thunderbolt 3 will advertise Thunderbolt 4 compatible, which they are, but that doesn't mean you get the 32Gbps minimum. Now to hit that minimum the port still needs to be served by the storage device and enclosure at that speed, but if possible, go for true Thunderbolt 4 ports & cables. 

The thunderbolt cables will be a bit chunkier than the average usb-c cable, and have a thunderbolt symbol, and make sure that it is labelled 4 if you want the Thunderbolt 4 standard cable, though they will be a bit more expensive.

<img width=350 alt="thunderbolt cables" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a26525e0-4344-452a-bf5b-39ffe16987c9>

# Part 2: Storage Devices
Now that we know which connection we are going to use, we should choose a Storage device capable of saturating the connection to get closer to the maximum speed. A discussion the applicable storage types will follow

## Confounding factors
Storage devices controllers
What are NAS's <- a computer whose job it is to store and serve data to other computers.
NAS controllers
What is RAID
Connections

## HDD
Hard disk drives are those disks that spin around to read the data. They are the slowest storage form as they physically need to move to position the disk so the arm can read the data. Their advantage is that you can find them in large capacities at the cheapest prices of any of the storage forms, but with the fastest HDD on the market, the Seagate's Exos 2X18 HDD, only theoretically capable of 524MB/s, so more like 250MB/s in the real world, and the average HDD performs at around 80-160MB/s. Taking the example of serving a single 250MB volume from the beginning, a HDD will only be able to serve that in around 1 second in a realistic best case scenario. They have significant drawbacks when working with this much data due to the latency they introduce. Though some modern HDD's like the Seagate Exos 2X18 also include moderately sized SATA SSD caches, which can speed up some retrieval requests if the data you request ends up in that cache. If you are ok with the additional annoyance and friction of the lowest read/write times, HDD's offer the highest capacity per dollar. 

A recommended setup to store all of the scrolls would be either one large 24TB [Seagate Exos X18](https://www.amazon.ca/Seagate-Exos-ST14000NM000J-Hard-Drive/dp/B09DVS8LDW/ref=asc_df_B09DVS8LDW/?tag=googleshopc0c-20&linkCode=df0&hvadid=579033760296&hvpos=&hvnetw=g&hvrand=17276357456335899284&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9000414&hvtargid=pla-2006370371693&mcid=c9d5f34b0d433945aa273ea1193318ef&th=1) or similar HDD, or buy two smaller 14TB ones and RAID 0 them with a NAS, or in your computer, that has two or more 3.5inch bays that is capable of supporting at least USB 3.0 (5 Gbps) speeds to further push read write performance towards the theoretical ceiling. An example of a NAS that can support this is the [QNAP TR-002](https://www.qnap.com/en-us/product/tr-002), as it has 2 3.5 inch SATA bays which should be compatible with HDD's, offers USB 3.2 or 10Gbps connectivity and has RAID 0 configurations available. The thing to remember with a NAS is that the chip on them is a massive potential bottleneck, and getting more expensive ones with better hardware is the only way to alleviate that. [This video](https://www.youtube.com/watch?v=a4zSiqL3_xs) goes through some good 2-bay NAS's.

The most important thing here is to make sure the connection is not the bottleneck (so USB 3.0, or 5 Gbe ethernet or better), we want the HDD or NAS controller to be the bottleneck as those are the expensive parts. The main benefit is that you could easily get all the scrolls, segments and fragments on external HDD's for well under $1000 usd, and even less if you already have the HDD Bays available.

_Disclaimer: this is my best guess, I haven't bought or tested any of these products so cannot comment, let alone guarantee on actual real world read/write speeds attainable. They vary by device and OS a bit anyway._

## SSD Intro
There are more form factors and standards of SSD's than HDD's, and we will go through the relevant ones to the Vesuvius Challenge. The first broad split is between SATA and NVMe SSD's. But first we will explore some of the key components of SSD's so we can understand their benefits and limitations

SSD's, or Solid State Drives, don't use moving disks, but instead use NAND flash memory cells. This means they are solid and don't move when operating, so Solid State is a pretty descriptive name. The NAND cells store the actual data, and are used in four common ways. A NAND cell can be used as a SLC (Single Layer Cell), MLC (Multi-Layer Cell), TLC (Tri-Layer Cell), or QLC (Quad-Layer) cell. A SLC stores only one piece of information per cell, but is the easiest to write to, so they are the fastest type, but with lower capacity. The MLC, TLC, & QLC store 2, 3 or 4 bits of information each, allowing for higher storage density and therefore more capacity each, but lower write performance as well. The read performance of each type is fairly similar. A NAND cell doesn't have to be set as a single type, as modern NAND cells can be dynamic, acting as a SLC at one point and becoming a TLC later etc. Some SSD's may advertise that they have a SLC cache, meaning some of their NAND cells are set aside as static SLC cells to write to faster. 

More modern SSD's typically use dynamic caches, meaning when writing they use all their available cells as SLC to write to. Then later on when the SSD is idle and no longer writing, it will rearrange all these SLC cells into the more dense MLC, TLC, or QLC cells. This is why your SSD may heat up when you are not using it, it is packing its data more efficiently so the next write can be faster. This SLC dynamic cache increases write performance, but only as long as there are empty cells to use when writing. 

This causes two problems for the Vesuvius Scroll Challenge. If you fill up a SSD with the TB's of scroll data, suddenly there is a lot less dynamic SLC cache to work with, so the write speed lowers. Secondly, when writing TB's of data at one time, like copying a scroll onto an external SSD drive, we can saturate, or fill up all the cells allocated to be SLC cells. Both of these situations result in the same thing, the drive now has to write new data as MLC, TLC, or QLC (or rearrange old data to those) instead of writing to SLC, which drastically reduces the write speeds. 

<img width=350 alt="fresh_8TB_SSD_benchmark" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/6ad3ce3c-8e36-4a33-b6d8-896617c046a2>
<img width=350 alt="near_capacity_8TB_SSD_benchmark" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/1916d376-d93f-4aea-afd9-5f6dba0c6044>

The image on the left shows the benchmarked performance of an M.2 NVMe SSD in an external enclosure when new and nearly empty. The image on the right shows the same SSD and enclosure performance when nearly full, you will notice that the sequential write speeds are only 1/3rd of what they originally were. 

<img alt="M.2 uncooled endurance" width=500 src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/fa5be320-aa00-4855-8a88-143ab553fce4>

This chart shows performance curves of two M.2 NVMe SSD's. You will see that they start off writing blazingly fast, then drop to a much lower rate, then drop even further. The SLC dynamic cache is one of two factors as to why this drop in performance is happening, but the SLC cache should be able to sustain higher performance for more than a few seconds. 

## SSD Cooling
The other major confounding factor is that SSD's organize their cells and what data will go where and with as SLC or TLC etc with a controller chip. This controller chip can get hot and easily cause thermal throttling under sustained loads, drastically reducing performance. This is especially prevalent in the most common M.2 SSD form factor as it is especially dense.

Now SSD controllers don't need as much cooling as a CPU or GPU, but ensuring they have a heat sink and a fan to move air over their heat sink when under heavy continuous read or write loads helps the SSD perform at higher rates for longer as the controllers SLC Cache implementation should be the limiting factor, not the SSD controller overheating. 

I ran some tests with large file transfers with a M.2 SSD and a usb 4, (thunderbolt 4 compatible, not thunderbolt 4) rated external enclosure uncooled, and with cooling which produced a stark difference. Though these results are limited to the instability of the enclosure I used with a 8TB SSD, I will explain later. 

I go a bit into the weeds here, so if you want you can skip to the [SSD Cooling Conclusion](#ssd-cooling-conclusion)

**Cooled test with 8TB drive**

![water_pot_method_start](https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/69d09dfb-1e41-4e48-8f0b-9f90bad38812)
![water_pot_still_going400+GB](https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/11902986-b20b-4270-8062-cf310b7085fa)

The first image shows the rclone rate at the start of the large write, at 1.229 GiB/s, quite fast. The second image shows the rate as 758 MiB/s after transferring over 400GB of data. This shows the performance did drop substantially, but maintained a reasonably high level until completion. 

I don't have uncooled results with the 8TB drive because, the HyperDrive enclosure advertised itself as compatible with SSD's up to 16TB (though I couldn't find a 16TB M.2 ssd) and the product page didn't mention any limits, as I remember specifically looking for one as I had got a cheap enclosure that in the fine print only was compatible with 2TB SSD's, so I was on the lookout. There was no listed limit so I got the enclosure. Then when writing uncooled, around 200GB in, the drive would get really hot and disconnect itself. MacOS then refused to mount it again. I had to go plug it into a windows computer with a lower standard usb-c cable, as windows wouldn't pick up the thunderbolt cable for some reason, and it would detect the drive, tell me there was a problem, and scan and fix it in a few seconds, then I could plug it back into my mac and it would work again. Obviously this is very suboptimal. Cooling the drive prevented this from happening. Now this is probably the enclosures fault, or perhaps the SSD's as 8TB sizes are on the edge of M.2's capabilities, but cooling it resolved the issue. I then later checked the product page again, and a new picture had appeared in that week, now only claiming it was compatible with up to 4TB M.2 SSD's...

The ad:

<img width=400 alt="16TB false advertising" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/b654e9c3-e094-4130-9e91-2c325ced2306>

The reality:

<img width=400 alt="4TB actual spec" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/c233b880-7e25-4d5a-9867-89e75b8204e1>

Though additional cooling stabilized the enclosure with the 8TB SSD, and perhaps a driver update in the future could fix it, I was a little peeved at being duped here. I will talk more about external M.2 SSD enclosures later, but I would heisatently recommend the [Zike Drive](https://ziketech.com/products/zikedrive-worlds-first-and-fastest-usb4-ssd-drive?variant=42809341608097) as they list 8TB and 16TB in the spec sheet, which hopefully the engineers wrote instead of the marketing team. It also looks to have a better cooling design, with or without a supplemental fan. Though I would still recommend a fan for large writing loads. The issue is I haven't found a video review trying it out with a 8TB+ SSD and writing TB's of data at a time. 

After finding out the hyperdrive enclosure only really worked with 4TB SSD's, I sourced one to test it, and the 4TB M.2 SSD worked much better than the 8TB one, even reading and writing much faster without a fan, and obviously not crashing out as described. 

<img width=586 alt="initial 4TB write speed" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/e483fd0c-d974-41b3-914a-3964a419515b>
<img width="586" alt="4TB_finish_write_Speed" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/dea13e06-0e12-4021-8fef-ded5efa39f81">

Above is the initial, and stabilized 4TB SSD write speeds under load with the external hyperdrive SSD enclosure.

Thus if you want an external SSD enclosure, I can only recommend using up to 4TB M.2 SSD's with it, but they are much cheaper per TB anyway, faster in real world conditions, more stable. 4TB is enough for an entire scroll anyway, but 4TB isn't enough to store Scroll 3 or 4 in the volume cubes, and then do some operation that requires you to store another copy, so there are limitations to this solution.

TLDR there are reasonably priced usb4/thunderbolt4 capable external M.2 SSD enclosures capable of reading and writing around 3500MB/s such as the hyperdrive and zike drive, but I can only confirm that they are stable and hit that performance cap with 4TB or less SSD's as of march 2024. The zike drive and other solutions are untested at higher than 4TB SSD's. I also suggest additional cooling with a fan for heavy write loads, like copying a scroll to the drive. A full list of external M.2 SSD enclosure using the latest ASM2464PD controller that should be able to saturate a 40 Gbps Thunderbolt 3 & 4 or USB4 connection is available [here](https://dancharblog.wordpress.com/2024/01/01/list-of-ssd-enclosure-chipsets-2022/).

### SSD Cooling Conclusion
Cooling your SSD definitely makes a difference for how long it can perform at higher speeds when under large (>200GB) write loads, a simple additional fan as pictured [here](#recommended-fan-cooling), or heatsink if it is in a case with air cooling, should suffice for the SSD cooling requirements. M.2 SSD's seem stable up to 4TB sizes, with 8TB sizes offered, but with some substantial speed penalties(they are still fast though), & potential reliability concerns with enclosures.

[skip optional section](#sata-ssds)
### Optional: how I tested the external drives with cooling, without a fan...
As I didn't have a proper cooling solution, I explored this in a very dangerous, risky way. I benchmarked performance of my external SSD uncooled, and cooled, by putting it in a plastic bag and submerging it in a pot of water. 

### Forbidden water cooling

<img width=500 alt="Forbidden water cooling" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/3e63817b-cdfe-443b-812d-a6ccbb61e58e>

This was a surprisingly effective cooling technique due to waters extremely high heat capacity. But don't do this, just buy a usb controlled fan, it cooled the enclosure well enough and doesn't introduce catastrophic failure risk.

###Recommended fan cooling

<img width=500 alt="Recommended fan cooling" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/634114d3-47b6-4cf9-b464-0ec42f2e4695>

But if you are curious, have a risk tolerance that is a bit too high like me, you can read the forbidden cooling technique section below which tells my story of me using the 'water pot cooling technique' as I dubbed it, how I almost short circuited my 8TB SSD, and what I learned so you can use this technique as safely as possible. But no really, just buy a cheap [fan](https://www.amazon.ca/dp/B08ZSJFNMS?psc=1&ref=ppx_yo2ov_dt_b_product_details) to use during heavy write loads with external SSD enclosures.

## The forbidden water pot cooling technique
The technique, as picture above is to put your external SSD enclosure in a plastic bag, then submerge it in a pot of water. This does effectively cool the SSD and I used it while downloading the data with a cheaper enclosure that didn't have much metal and got really hot. It went fine for a few hours but around 5 hours in when I went to check it, the water had warmed up quite a bit so I changed it with new colder water. The next time I came back I noticed some condensation in the bag and aborted. No damage was done, but I should've stopped there, or at least figured out why, but I thought, oh maybe the bag was too thin and some water go through somehow, but that wasn't the case as I found out. The next time I used the technique was to see if thermal throttling was causing the slower performance. So I thought, use a thicker bag and it should be good, so I got a much thicker, and larger freezer ziploc. Also the water gets warm eventually so, use colder water so that takes longer. Both of these decisions, though perhaps logical with the understanding I had at the time where both exceptionally bad ideas. The condensation I had noted in the bag before hand was exactly that, condensation, not water that had gone through the plastic somehow.

Condensation forms when warmer air is cooled to below its dew point and some of the water molecules become water droplets. Using the larger bag had allowed there to be more air in the bag, and the colder water cooled the enclosure, and the air in the bag so much that when I came back 10 minutes after starting, there was a good inch of water in the bag! I thought it must of had a leak but after frantically extracting the enclosure and SSD, the bag upon inspection was water tight. The larger amount of air and drastic cooling had caused this enormous amount of condensation. Now the external drive did have an IP55 Water resistance rating, but that may of only been with the rubbery case on, and I had taken it off thinking it would slow down the cooling with the water, and that rating was probably meant for splashes not sitting in an inch of water for minutes at a time. Upon opening the enclosure, water had penetrated into the enclosure and was sitting directly on the M.2 slot connection and SSD, and may of been there while under operation. 

At this point I thought I must of short circuited the enclosure, and probably the SSD as well, but the only thing to do was to let it dry out and see what happened. A few hours later I got inpatient as this was weighing on my mind as to how stupid I could've been to think putting an SSD into a pot of water was a good idea and the uncertainty was weighing on me. I tried plugging in the enclosure without the SSD in it and heard electrical sounding crackle, like an electric fly swatter finding its target. I thought that surely the enclosure was done for, and if it wasn't before, it certainly was now. But the next morning, in a solemn mood I put the enclosure back together with the SSD to confirm its status as dead, and by some miracle it worked!?!

Now surly after this episode you think I wouldn't try again, but I still needed to know if thermal throttling was affecting the performance. So I researched condensation and came up with a protocol to prevent it. First, use as small a bag as possible,and push as much air out of it so it is stuck against the enclosure as much as possible. This reduces the amount of air, and moisture in the bag that produces the condensation in the first place. Secondly, use lukewarm, ideally room temperature water. The condensation is risk is from the air in the bag getting too cold, so if the water is air temperature already, and only going to get warmer throughout operation, condensation should not occur. And finally, inspect the bag beforehand to make sure it actually is water tight, and ideally use a water resistant enclosure, with all the pieces on it. 

Using these learnings and this protocol, I was able to confirm that a cooled SSD was able to perform at higher speeds for longer than an uncooled one! I will present the findings in the next section.

But I would not recommend doing this, as mentioned, I also got a [usb-controlled fan](https://www.amazon.ca/dp/B08ZSJFNMS?psc=1&ref=ppx_yo2ov_dt_b_product_details) and this cooled the SSD sufficiently, without the risk of dramatic tech episodes.

---

If you want to know even more SSD terms, check out this SSD dejargonizer [article](https://www.pcmag.com/news/buying-a-solid-state-drive-20-terms-you-need-to-know) from PC mag.
## SSD types and form factors

The following sections will discuss the different types of SSD's, their form factor, and their advantages and disadvantages. We will cover SATA SSD's, as well as NVMe SSD's in the M.2 and U.2 and briefly mention E.2.
## SATA SSD's

## NVMe SSD's
### NAND flash SLC, MLC, TLC, QLC & SSD write times under load; Static & Dynamic
Cost for capacity vs cell layout. TLC is M.2 Standard with SLC cache
Controller/chip performance kneecapping.
Note on 3D NAND
## M.2 SSD
- E.2 SSD
## U.2 SSD

## RAID


# Storage Device External Enclosures/NAS

 









