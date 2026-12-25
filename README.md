# qrlp64
![qrlp64](qrlp64.jpg)
![handwire](qrlp64-handwire.jpg)
 64 keys row staggered wireless split keyboard with dongle screen support.
 this zmk keyboard uses [damex's esb fork](https://github.com/damex/zmk-feature-split-esb) from the original ZMK firmware, with patches made by [charlesmst](https://github.com/charlesmst/zmk-config-generic) to be able to build the firmware on github workflows.
 without these 2, along side with help for the code from AI, the project would not be possible.
 heavily inspired by [CB70](https://github.com/chadbailey59/CB70)

backstory of how this keybard came to be:
i should first start with my qrsplit64, as this is pretty much an low profile wireless version of it.
the main reason i made that keyboard is because i wanted a split keyboard that allows my arm to be spread wider then i play rhythm game(osu!mania), while also retaining the row staggered layout
honestly, having the row staggared layout was the main reason i wanted to make a custom one, and most of the split layouts out there have a column staggered layout, but i cant be bothered to learn a new layout lol, and i dont have issues with any sort of hand pain anyways

that being said, after i had made qrsplit64 back in 2025 october during my semester break, i thought that i would stop making more(i had another one with column staggered but it had alot of issues as it was my first time handwiring) since it fulfilled all the criterias i wanted. fast forward to 2026 june and i found myself having yet again way too much free time on my hands and went around looking for inspiration on split keyboards again.

i had the idea of making my qrsplit64 wireless initially, but at that time ZMK has BLE connection only, which has a huge latency alongside with the refresh rate capped at 125hz, which is not ideal at all for playing rhythm games. this time, while scrolling through the ZMK discord looking for a solution for getting 1kHz, i found damex's ESB implementation won ZMK, which allows for 1kHz while using a dongle, which was perfect

i went ahead and planned out my keyboard and built it. hardware side, its pretty easy since i've done it before, but on the software side, oh man it was alot of troubleshooting. there was 2 issues, the first, which i suspect was that i placed the dongle too far away from my keyboard, as i kept getting disconnections while playing games. the second was the hop channels. now this issue, took me 2 whole months to realize it. ater i made the decision of placing my dongle in the middle of my keyboard, i still experience a periodic disconnection of my keyboard, and it wasnt until the constant tweaking of the ESB hop configurations, mainly trying of use a few hop channel that works well, that i finally tried to stick to just a single channel as see what happens, and well it worked wonders. i didnt thought of this because in the ESB repo it shows an examply of using a few channels, which i took for granted lol