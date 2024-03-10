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

### A brief note on 3D NAND
If you see the term 3D NAND, it just means that the SSD isn't prehistoric. Essentially early SSD's laid out their NAND cells in one 2D plane. Then they ran out of room, so they stacked them on top of eachother, thus going 3D. That's all that 3D NAND means.

If you want to know even more SSD terms, check out this SSD dejargonizer [article](https://www.pcmag.com/news/buying-a-solid-state-drive-20-terms-you-need-to-know) from PC mag.

## SSD types and form factors

The following sections will discuss the different types of SSD's, their form factor, and their advantages and disadvantages. We will cover SATA SSD's, as well as NVMe SSD's in the M.2 and U.2 form factors and briefly mention E.2.

## SATA SSD's
SATA SSD's use all the same parts as NVMe SSD's, having a controller and the NAND flash memory cells. SATA differs in its form factor, looking like this:

<img width=400 alt="SATA Example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/f15eb031-55a5-4373-b44b-7b48e4bcc482>

They are called SATA SSD's as they use the SATA (Serial Advanced Technology Attachment) interface, the same as a typical HDD. So they can be install in a 2.5" or 3.5" HDD bay. They are an older and (hopefully) cheaper technology than the NVMe SSD's we will discuss. The downside is that the SATA connection itself is limited to 6Gbps, assuming it is the most modern SATA III, and lower if older than that. 

<img width=450 alt="SATA standards" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/17710275-b94e-4640-b4c9-153c1743d0df>

Due to this fairly low 6Gbps ceiling which can easily become a bottleneck, I don't consider them to be a great solution. But if you just want something noticeably faster than the average HDD drive, and reasonably priced per TB, SATA SSD's do come in pretty large sizes, like the 8TB SAMSUNG 870 QVO SATA III SSD 2.5". If you do go ahead with a SATA SSD, make sure it is at least SATA III. SATA SSD's are the middle ground between lowest price per TB and high capacity (HDD's), and best read/write performance (NVMe SSD's). Once again, under heavy write loads you may need to manage the thermal situation with some sort of additional cooling, and may/will experience slowdowns.

## NVMe SSD's
NVMe SSD's use the NVMe (Non-Volatile Memory Express) connection standard, but are still made up of the same NAND cells and controller chips as SATA SSD's. The NVMe connection allows them to use PCIe lanes, which were explained before. This opens up far faster speeds than the SATA standard can achieve, removing the interface as the bottleneck (usually) and moving it to the SSD controller and NAND cells themselves, aka the expensive parts where we want the bottleneck to be. NVMe SSD's come in a few different form factors, and we will discuss the most common M.2 form factor as well as the E.2 and U.2 form factors.

## M.2 SSD
The M.2 form factor is the most common consumer form factor, with most modern motherboards containing at least one M.2 slot. M.2 SSD's look like this: 

<img width=400 alt="M.2 SSD example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/e813fe04-b2dc-4b77-b584-2d5ed5534e53>

But there are a couple things to know about M.2 SSD's and their M.2 slots. First is that picture is of the standard 2280 size, or 22mm x 80mm. M.2's can also fairly commonly come in 2260, or 2230 sizes and still fit in a typical M.2 bay. There is also the 22110 size, which is mostly used for enterprise applications and will not fit in the typical consumer bay. 

The M.2 connector itself is essentially a different form a PCIe connection, though is never more than x4 slots, and the connector comes in different keys.

<img width=300 alt="M.2 keys" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/6f8bdd0f-4cf8-40ec-b847-f67c6059b299>

Luckily the fastest M key that uses the full 4 PCIe lanes is also the most common on motherboards, but making sure that what you buy with a M.2 connector is using the key you expect is important. Also check that the PCIe generation is what you expect so you don't end up with PCIe3x2 M.2 connector for your PCIe4x4 SSD and wondering why it's only 1/4 as fast as you are expecting.

The typical Gen 4 M.2 SSD on a fully specced M.2 connector will be capable of the highest single drive read write speeds of ~7000MB/s, but this is peak speed, and the current M.2 form factor is only capable of this for a few seconds out of the gate (which usually demolishes most consumer use cases, but not ours). 

M.2's are common, fast and compact, making them a solid choice, but as discussed in the SSD Intro, they are targeted for the consumer workload. This means copying maybe a few dozen GB's around at a time, not the TB's of data the Vesuvius Challenge demands. Their very compactness is working against them here as that means under heavy loads, especially write loads, they can heat up and thermal throttle. Thus they require some sort of cooling from a heat sink and airflow for the Vesuvius workloads. Also though 8TB M.2's are offered, from my testing I can only recommend going up to 4TB as the 8TB is on the edge of the technologies capability, meaning lower real world speed, potential lower reliability and all in all more headaches to use. 

As we will discuss later in the enclosure part, there are solutions with RAID to use multiple M.2 SSD's together to achieve lower thermal loads, larger effective drive space, and perhaps even higher speeds.

### Brief note on E.2 SSD's
E.2 SSD's are the enterprise version of M.2 SSD's, they use the same connection but are longer and have higher capacities, and are nearly impossible to find and actually buy. The difference is, unlike consumer workloads, enterprise customers expect their storage to run near its peak speeds for far longer. This results in enterprise devices advertising lower speeds than consumer devices, but (usually) actually providing them for longer periods of operation. There are some NAS devices compatible with E.s SSD's and this may be a good solution, but I was literally unable to find s single E.2 SSD to buy in ~15 minutes of searching. 

## U.2 SSD
We have reached the grand daddy of SSD formats, the U.2 SSD. This form factor is the one powering the majority of SSD driven data centers and has some very promising properties for the Vesuvius challenge workload. U.2 SSD's look like this: 

<img width=400 alt="U.2 SSD example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/84468c3f-d9d0-4ca4-8d5a-f10f040076be>

The U.2 standard is just the connection, but in practice they only come in a 2.5" form factor, similar to SATA SSD's, but dont try to plug them into a SATA slot, they may not be compatible, and even if they are, kneecapping it to that 6Gbps rate is a tragedy if you get one of these things. U.2 SSD's can come in massive capacities, 8TB, 16TB, and maybe even 32TB or 64TB if you want to go unicorn hunting. The U.2 standard is underlaid by a PCIe x4 connection, typically either gen 3 or 4. allowing for theoretical maximum rates through the connection of 4GB/s or 8GB/s, but you wont see U.2 SSD's advertising these numbers. Instead they will take a more conservative, realistic number like 3000MB/s (3GB/s), advertise, and actually consistently deliver that! 

This means they are actually slower for small transfers than M.2 SSD's that try and deliver every bit/s the PCIe slot can handle, serving a few GB's as fast as possible, but also causing massive heat build up and having to thermal throttle after only a few seconds of operation. Even with cooling their performance will degrade, and their performance gets even worse with increasing workloads, especially when uncooled. 

U.2 SSD's are more steady, and heat build up is less of an issue simply due to their larger form factor, so the heat is more spread out simply due to that. Add a fan blowing over them or their heatsink and they are ready to deliver their advertised speed 24/7. A M.2 is like a sprinter, and a U.2 is like a marathoner, and the full Vesuvius Data is definitely a marathon.

Now U.2 SSD's sound pretty great, but actually finding one, especially new ones, is very difficult as they are sold to enterprise customers. Instead of a buy now button, you will find a make a sales inquiry button as they are usually sold in large batches to fill up data servers. Additionally they are more expensive per TB than M.2's. Also, unless your daily driver has been running on server grade hardware, you wont have a U.2 slot ready to go. But all of these problems can be overcome.

I have found that eBay has a decent selection of used U.2 SSD's, and due to U.2's high endurance, they are safer to buy used than HDD's and M.2 SSD's and less likely to fail. But still read the fine print and see if the listing lists their operating hours, TB's transferred and disk health, and compare them to the spec sheet for that model to make sure you aren't buying a drive that has been absolutely abused and is ready to fail at any moment. Buying used can also help with the batch sales issue, and reduce the cost, even below new M.2 ssd prices per TB. Below is an example of an excellent posting on eBay for a used U.2 SSD, giving all the relevant information and usage reports: 

<img width=500 alt="U.2 eBay posting good example" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/4472e713-0725-4943-805e-7018f0b23897>

But that leaves one problem left with U.2. How can we actually connect it with our computer? I will discuss this in the Adapters, NAS's & External Enclosure section coming up soon.

### Brief note on U.3
If you dig into more, you may come across U.3. The U.3 standard includes cross compatibility with SATA and SAS connections, unlike U.2, but does not increase the speed or anything like that. So its less relevant to us, but if you find a good deal on U.3 hardware, its fully backwards compatible with U.2 so don't be afraid to pick it up.


## RAID
As you dig deeper into storage solutions, the term RAID comes up over and over. Clarifying what it is, and how it can benefit us will be important in the next section, so here is my RAID primer with the help of chatGPT: 

RAID, which stands for Redundant Array of Independent Disks, is a data storage virtualization technology that combines multiple physical disk drives into a single logical unit for the purposes of data redundancy, performance improvement, or both. RAID configurations are defined by levels, each offering a different balance of performance, redundancy, and storage capacity. Here's an overview of RAID levels 0, 1, 5, and 1+0 (also known as 10):

### RAID 0 (Striping)
**Data Striping:** In RAID 0, data is divided into blocks and each block is written to a separate disk drive. This means that the data is "striped" across the drives.<br>
**Performance:** Offers increased performance because read and write operations can be performed on multiple disks simultaneously.<br>
**Redundancy:** Provides no redundancy. In fact it makes failure more likely as f one disk fails, all data in the array is lost.<br>

### RAID 1 (Mirroring)
**Data Mirroring:** RAID 1 involves copying (mirroring) the same data onto two or more disks. This means each disk in the array is an exact copy of the others.<br>
**Performance:** Read performance can be improved since the system can read different data from multiple disks simultaneously. Write performance, however, does not see a significant improvement.<br>
**Redundancy:** Provides high redundancy. If one disk fails, data can be retrieved from another disk in the mirror set.<br>

### RAID 5 (Striping with Parity)
**Data Striping with Parity:** RAID 5 stripes data across multiple disks and also distributes parity information among the disks. Parity is a form of error checking that provides fault tolerance.<br>
**Performance:** Offers good read performance and better utilization of disk capacity than RAID 1. Write performance can be impacted due to the overhead of calculating parity information.<br>
**Redundancy:** Can withstand the failure of one disk without losing data, as the data can be reconstructed from the remaining disks using parity information.<br>

### RAID 1+0 (or RAID 10)
**Combination of Mirroring and Striping:** RAID 10 combines the features of RAID 1 and RAID 0. It requires at least four disks. Data is mirrored between pairs of disks (RAID 1 sets), and these sets are then striped (RAID 0).<br>
**Performance:** Offers high performance in both read and write operations due to striping and mirroring.<br>
**Redundancy:** Provides redundancy through mirroring. The array can withstand multiple disk failures as long as no two failed disks are part of the same mirrored pair.<br>

### Vesuvius RAID Conclusions
To use RAID, you will need multiple slots for, and of your chosen storage device. This can be a financial pro and a con, as you will probably have to pay for some sort of additional hardware to have that many slots (ideally on one board). The upside is you can buy multiple smaller drives instead of singular a big one, which usually means lower cost per TB as the larger capacity drives are usually more expensive per TB than the smaller ones and smaller drives are usually more stable and get closer to the advertised performance more often. 

The concept of RAID doesn't care which storage device you RAID with, but definitely using all the same technology, and ideally the exact same drive, is strongly recommended.

Looking at the RAID options above, if you are going to use RAID, I would argue that RAID 0 makes the most sense for the Vesuvius challenge. The data here isn't unique and is already backed up on the dl.ash2txt.org server and probably somewhere in the University of Kentucky as well. This reduces the benefits of additional data redundancy from the other RAID configurations. RAID 0 is the only one that does not reduce the storage space you can use, and improves performance. But RAID 0 does come with a risk. If one of the drives does fail, the data across all the drives is rendered useless as the striping relies on each drive to serve the data. This means the unlikely event of a failure would require us to re-download all the data we were storing. Unlike some situations we are not facing a total data loss, but we would have to probably spend days re-downloading all of it. The performance improvements of RAID 0 with SSD's on an external devices aren't going to provide a substantial enough difference for most to make this risk worth it, but RAID 0 allows those drives working in unison to be treated as one logical unit. This will reduce the friction and annoyance of having to remember which data is on which drive and changing data paths around in your code as all of the data is just on the one RAID array. This abstraction is what pushes me over the edge of recommending using RAID, and specifically RAID 0, unless you want to buy 2x as much storage and go for a RAID 1+0 setup to mitigate the data loss and re-download risk. But that is rather expensive.

To setup RAID you will need hardware that allows for it, which I will discuss in the following section. But you will also need software capable of setting up a RAID array, which usually isn't free for reliable software. Some things to note is that setting up a RAID array requires all the drives in use are erased, ideally they are a set of new drives. Also once setup, RAID 0 cannot be expanded without re-erasing all of the drives due to the data striping, so keep that in mind. 

# Storage Device External Enclosures/NAS
##Buying recommendations based on use case and connections.

 









