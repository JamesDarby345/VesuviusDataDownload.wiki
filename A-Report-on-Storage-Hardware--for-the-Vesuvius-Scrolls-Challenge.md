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

Usually x16 slots are reserved for a GPU as they need fastest access, and most consumer motherboards only have 1 or maybe 2 x16 slots. M.2 SSD's, a common storage option choice, though in a different form factor and with a different connector, also use the PCIe technology. M.2's are also be listed as 3rd, 4th, or even 5th generation, but the M.2 slot is set at 4 lanes. This is because it is hard to get SSD technology that can saturate, or effectively use more than 4 slots, though as we will see, not impossible (though expensive). Below is an example of an M.2 slot on a motherboard.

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
Now that we know which connection we are going to use, we should choose a Storage device capable of saturating the connection to get closer to the maximum speed. The 4 main types i'll discuss are HDD's, SATA SSD's, M.2 SSD's and U.2 SSD's.

## HDD
## SSD Intro
## SATA
## M.2 SSD
## U.2 SSD

## RAID

# Storage Device External Enclosures/NAS

 









