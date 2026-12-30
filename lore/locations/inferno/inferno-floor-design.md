> Exported from the [Inferno Floor Design](https://cursor.com/canvas/store-db05d904-287f-4387-aa6b-7959acd8bef3/85cac07c-d3b4-44f6-9d9e-3720eba72be6) Page on Dec 28, 2026.

# Inferno Floor Design

Inferno's layout: a bright Limbo ring entered through six sin doors, six shifting puzzle-piece sin wedges on one ground floor around Vance Camilo's Envy core, and a hotel tower above that only Envy can send guests into. Any remaining details that 888 has not settled are marked as proposals or left undecided.

- [Top-down club floor plan](#top-down-club-floor-plan)
- [The rigged game for souls](#the-rigged-game-for-souls)
- [The hotel tower](#the-hotel-tower)
- [Zone by zone](#zone-by-zone)
- [Lust and Envy's champagne rooms](#lust-and-envys-champagne-rooms)
- [Sin profiles (proposed)](#sin-profiles-proposed)
- [How to use this in a song](#how-to-use-this-in-a-song)
- [What real casino design does](#what-real-casino-design-does)
- [Remaining canon questions](#remaining-canon-questions)

## Top-down club floor plan

All seven sins share one ground floor. A bright outer ring, Limbo, runs around the whole floor and surrounds six middle wedges held by Pride, Gluttony, Greed, Wrath, Sloth, and Lust. The six wedges fit together like interlocking puzzle pieces, and all six back onto Envy at the center. Vance's center is an irregular, lopsided cluster of mismatched puzzle-piece rooms that keeps growing. This top-down plan, looking straight down at the club floor, is the main map of Inferno. It shows one example of how the floor might look at a given moment; the percentages are illustrative, not fixed.

The outer ring is like Limbo, the last ring before committing your soul. Souls in Limbo have not committed yet and can wait there to be helped. Confirmed canon: a soul is committed only when it leaves Limbo and enters a sin wedge or, if envy is its dominant sin, enters Envy's elevator. Limbo echoes Dante's First Circle in the Divine Comedy.

### Primary diagram: top-down club floor plan

The main map looks straight down at the club floor. Six large sin doors are set around the entire building, whose exterior still features the volcano, hellscape, and Fiery Pillar. In the example, clockwise from the lower left, they are Pride, Gluttony, Greed, Wrath, Sloth, and Lust. Every exterior door opens into Limbo. Envy has no exterior door.

![Top-down plan of Inferno's club floor: six exterior sin doors, the bright Limbo ring, six interlocking puzzle-piece wedges with Envy's veins, and Vance's Envy core, an irregular cluster of puzzle-piece rooms around its elevators](inferno-top-down-floor-plan.svg)

From outside to inside, the plan shows the six exterior sin doors, the bright Limbo ring, the six interlocking puzzle-piece sin wedges, a dashed ring of VIP Envy rooms with illusion displays, and Vance's core with its elevators. Light and color fade toward the center. Vance Camilo's Envy section is an irregular, lopsided cluster of mismatched, interlocking puzzle-piece rooms that keeps adding rooms wherever there is space. Its dark grey and black rooms, edged in purple, press into the six wedges; dashed rooms show further growth. Hidden corridors wind through the cluster to the central hotel elevators and spiral stair.

<details>
<summary>Route diagram: how patrons and guests move through Inferno</summary>

```mermaid
flowchart TD
    Outside["Exterior: volcano, hellscape, and Fiery Pillar<br/>Porte-cochère (proposal)"]
    Outside --> DP["Pride's large exterior door"]
    Outside --> DF["Gluttony's large exterior door"]
    Outside --> DG["Greed's large exterior door"]
    Outside --> DW["Wrath's large exterior door"]
    Outside --> DS["Sloth's large exterior door"]
    Outside --> DL["Lust's large exterior door"]
    DP --> Prom
    DF --> Prom
    DG --> Prom
    DW --> Prom
    DS --> Prom
    DL --> Prom
    subgraph Limbo["LIMBO — brightest outer ring: last ring before committing a soul"]
        Prom["Waiting area for arriving guests"]
        Prom --- Desk["Dante's concierge desk (default placement)<br/>Check-in and rap-sheet room keys"]
        Prom --- Shops["Patron gift shops and attractions"]
        Prom --- Tour["Dante's Private Tour<br/>Proposed route around Limbo"]
    end
    Shops -->|"Living visiting patrons"| Leave["Leave Inferno"]
    Prom -->|"Commit soul"| Pride["Pride — Lord Alistair Pavo<br/>Dance club · 16%"]
    Prom -->|"Commit soul"| Gluttony["Gluttony — Baron Balthazar Swine<br/>Five-star buffet · 14%"]
    Prom -->|"Commit soul"| Greed["Greed — Sterling Pica<br/>The Gilded Vault · 26%"]
    Prom -->|"Commit soul"| Wrath["Wrath — General Taurus Minos<br/>Irish sports pub + pit · 15%"]
    Prom -->|"Commit soul"| Sloth["Sloth — Lord Barnaby Bradypus<br/>Hookah lounge · 13%"]
    Prom -->|"Commit soul"| Lust["Lust — Lady Vivienne Vulpes<br/>Burlesque lounge · 16%"]

    Pride --> P["Spotlight Pedestal"]
    Gluttony --> F["Unnamed back chamber"]
    Greed --> G["Golden Touch Suite<br/>High-Limit Vault"]
    Wrath --> W["Front-Row Cage<br/>Illusory display"]
    Sloth --> S["Deep Sleep Suite"]
    Lust --> L["Champagne Rooms"]

    P --> Core
    F --> Core
    G --> Core
    W -->|"Guest reaches quota"| Core
    S --> Core
    L --> Core

    Pride -.->|"Trying to leave"| Exit["Guest exit trap: Pride's inner gift shop<br/>and Couture Rack, beside Envy's door"]
    Gluttony -.->|"Trying to leave"| Exit
    Greed -.->|"Trying to leave"| Exit
    Wrath -.->|"Trying to leave"| Exit
    Sloth -.->|"Trying to leave"| Exit
    Lust -.->|"Trying to leave"| Exit
    Exit --> Core["Vance Camilo's dark Envy core<br/>Growing puzzle-piece rooms, hidden corridors, and surveillance"]
    Core --> Elev["Envy's hotel elevators at the core<br/>Envy's own entrance · spiral stair (proposal)"]
    Elev --> Hotel["Endless numbered hotel floors"]
    Pride --- Gluttony
    Gluttony --- Greed
    Greed --- Wrath
    Wrath --- Sloth
    Sloth --- Lust
    Lust --- Pride
    Desk -->|"Dominant sin is envy: commits soul"| Elev
```

The arrows show routes through Inferno. Undirected lines between wedges show neighboring puzzle pieces.

</details>

| Sin | Host | Venue | Envy spaces shown | Example share |
| --- | --- | --- | --- | --- |
| Pride | Lord Alistair Pavo | Dance club | Spotlight Pedestal, Couture Rack | 16% |
| Gluttony | Baron Balthazar Swine | Five-star buffet | Back chamber | 14% |
| Greed | Sterling Pica | The Gilded Vault | Golden Touch Suite, High-Limit Vault | 26% |
| Wrath | General Taurus Minos | Irish sports pub + pit | Front-Row Cage | 15% |
| Sloth | Lord Barnaby Bradypus | Hookah lounge | Deep Sleep Suite | 13% |
| Lust | Lady Vivienne Vulpes | Burlesque show and strip club | Champagne Rooms | 16% |

**Diagram legend:** The six large labeled doors around the exterior open into Limbo, the brightest outer ring. Limbo holds patron gift shops, attractions, and Dante's concierge desk (default placement). Inside Limbo, the six wedges interlock like puzzle pieces. White inner doors mark where a guest crosses from Limbo into a wedge and commits their soul. The dashed ring marks the illusion displays. Other white marks indicate doors between inner zones. Thin black lines edged in purple are Envy's spreading veins, which branch outward from his entry point in each wedge. Pride's gift shop, the trap exit for guests trying to leave, sits at the inner end of the Pride wedge, beside Envy's door, which is edged in purple. The core holds Envy's elevators.

The interactive Page lets the reader show the veins drawn back, midway, or advanced; reset the example; and select a sin to add or remove souls, send guests who reached their quota to Envy, or shrink that wedge to a coffee shop. Example counts only: Pride 16, Gluttony 14, Greed 26, Wrath 15, Sloth 13, Lust 16. Sending guests who reached their quota to Envy shrinks that sin's wedge and enlarges Vance's center by adding puzzle-piece rooms. A wedge stops shrinking at the size of a coffee shop; the narrow angles in the diagram stand for that minimum and are not to scale. The veins are drawn at the same thickness in every wedge, so they take up a larger share of a smaller wedge. These controls change only the diagram.

| From the edge inward | Light and color | What guests find |
| --- | --- | --- |
| Six exterior doors | Cheerful colors around the whole building, beneath the Fiery Pillar and beside the volcano and hellscape | Entrances line the entire exterior. Pride, Gluttony, Greed, Wrath, Sloth, and Lust each have a large signature intro venue door from outside, and every one opens into Limbo. Coming through an exterior door does not commit a soul. Envy has no street door; Envy's own entrance is the elevators at the core |
| Limbo, the outer ring | Brightest and most saturated band: cheerful colors, with each stretch taking on the color of the wedge beside it | The outer ring is like Limbo, the last ring before committing your soul. A full loop in either direction where arriving guests wait to be helped before committing their souls. Default placement: Dante the duck's concierge desk is here. Dante hands each guest a room key, a personalized rap sheet of their crimes on Earth by sin percentage, which routes the guest to a sin wedge or, if envy is their dominant sin, straight to Envy's elevator. Gift shops and attractions in this ring entertain visiting patrons |
| Front of each sin wedge | Still colorful, but dimmer than Limbo | Crossing the door from Limbo commits the guest's soul. Inside are the dance floor, buffet, gaming tables, pub, hookah lounge, or burlesque stage |
| Back of each sin wedge | Light fades and colors turn muted | Ceiling lights thin out; the VIP Envy door is dressed as a glamorous upgrade |
| VIP Envy rooms | Dark grey, with only traces of the wedge's color | Blind wall, Vance or his minions, and glamorous displays. Much of what guests see here is thematic window dressing: the displayed people are illusions that tempt them to sin more and prove they belong in the VIP section |
| Guest exit trap: Pride's gift shop | Dark inner area beside Vance's center | A committed guest who tries to leave is directed to exit through Pride's gift shop, immediately beside Envy's door. After buying souvenirs, the guest walks straight into Envy's waiting arms. Living visiting patrons leave through the separate gift shops on the Limbo ring |
| Vance's center | Darkest point: drained grey to black, with purple accents | An irregular, lopsided cluster of mismatched, interlocking puzzle-piece rooms that keeps adding new rooms wherever there is space. It contains hidden corridors, the surveillance room, and the permanent bank of hotel elevators and the stair. Envy has no exterior entrance; these elevators are Envy's own doors. The other six hosts cannot enter |

Walking around Limbo keeps guests in the brightest outer band, with their souls not yet committed. Once a guest crosses into a wedge, every step inward loses light and color. The back of each wedge opens directly into its VIP Envy room, and every VIP Envy room opens into Vance's hidden corridors, which wind between Envy's puzzle-piece rooms. Hell ignores gravity and ordinary spatial logic, so a guest can fall downward and still arrive inward, upstairs, or wherever the passage leads. A possible lyric image, proposed only: the chameleon in the center takes the color that the rest of the building loses.

> **The reveal: Vance controls the whole hotel.** Every sin venue backs onto Vance's center, and the hotel rooms can be reached only through an Envy room. Every lost soul ends up in his tower, whose floors go on forever inside even though the building has a top when seen from outside. Dante, who represents the devil, knows Vance controls the hotel. The other six sins do not. Canon: Vance has the most power in the hotel, but he hates how it works, because he is always the busiest. He envies Lord Barnaby Bradypus, who gets to relax, smoke, and watch people fall through his expertly designed traps, such as the sinking pillows. Vance, meanwhile, has to keep working nonstop to make everyone envy him. This is hell, so no one can be happy, not even him.

## The rigged game for souls

The six hosts compete for souls because each soul gives its host a bigger piece of the pie. Dante's room keys determine which wedge a guest starts in. They also fight Vance over territory, believing he is doing the same thing they are. Vance always wins: every soul eventually passes through Envy on the way to the hotel, so he collects all of them without competing. The other six envy him because the game is rigged. Vance envies someone too: Lord Barnaby Bradypus, the sloth who runs Sloth's hookah lounge. Vance has the most power in the hotel, but he hates how it works, because he is always the busiest. Barnaby gets to relax, smoke, and watch people fall through his expertly designed traps, such as the sinking pillows, while Vance has to keep working nonstop to make everyone envy him. The envy runs both ways. Canon: Vance knows he is on the heavy side of the treadmill. Controlling the torture takes perfect planning and coordination, and what the other sins see as disinterest is really stress; he has no time to talk, even though he would like to. Canon: the other sins read his aloofness as arrogance or scheming instead of overload and loneliness, which deepens the envy between them. Canon: Vance knows everything from watching everyone as he deals with them. His surveillance core, the casino's eye in the sky, lets him see everything the other sins do, even in the bathrooms; keep this implied and PG-13, with a knowing wink. When he does talk to someone, he comes across as judgmental and creepy, because his stress never leaves him time for a real conversation that would build a relationship, yet he already knows far too much. He would still like to connect, though he never says so, and all that context without any rapport is exactly what makes him unsettling whenever he tries.

- **No one can be happy** (Canon): This is hell, so no one can be happy, not even the winner. Vance has the most power in the hotel, but he is always the busiest and envies the relaxation of Lord Barnaby Bradypus.
- **Envy feeds on surfaces and missing context** (Canon): Envy can reach into anything, because it feeds on surfaces and missing context. People envy the polished outside of others without knowing what is happening inside, like a couple who look happy in public while abuse goes on at home. Most people envy something that doesn't really exist. Inferno's floor makes this literal: its illusion "people" are bait that guests envy. Vance is the only one with full context, which is why he can't be happy. This anchors his capstone track.
- **Limbo is the last threshold** (Canon): The outer ring is like Limbo, the last ring before committing your soul. Souls wait here to be helped, and their souls are not yet committed. Confirmed by 888: a soul is committed only when it leaves the Limbo outer ring and enters a sin wedge, or enters Envy's elevator if envy is its dominant sin. Receiving a room key assigns a route but does not commit the soul. A guest whose dominant sin is envy skips the six wedges. The name echoes Limbo, Dante's First Circle.
- **Six exterior entrances** (Canon): Entrance points line the entire outside of the hotel. Each of the six sins has its own large signature intro venue door, and each opens into Limbo. Envy has no exterior door; Envy's own entrance is the elevator bank at Vance's core. The doors at the back of the six wedges still lead into Envy's rooms. The volcano, hellscape, and Fiery Pillar remain the building's exterior look.
- **Wedges interlock like puzzle pieces** (Canon): The six wedges in the middle fit together with interlocking puzzle-piece edges. Each wedge's size still follows the souls it holds, and every wedge still backs onto Vance's Envy core.
- **Visiting patrons and guests** (Canon): Visiting patrons are living visitors who come and go. They enjoy the gift shops and attractions in Limbo and can leave through those outer-ring shops. Guests are the souls who check in with Dante; once a guest commits their soul, that guest never leaves Inferno.
- **Separate exits for patrons and guests** (Canon): There are two different exit routes. Living visiting patrons shop in Limbo and leave the building from the outer ring. A committed guest who tries to leave has only one apparent exit: through Pride's gift shop at the inner end of the Pride wedge, immediately beside Envy's door. The guest buys souvenirs and then walks straight into Envy's waiting arms. The Limbo shops are real exits only for visiting patrons.
- **Dante's concierge desk is in Limbo** (Default): Dante's desk, where guests receive their rap-sheet room keys, stands in the Limbo ring by default. This is a placement suggested by Deep Dive, not settled by 888, and the desk can be moved without changing the rest of the layout. The diagram draws it in the part of Limbo nearest Greed when that space is large enough, or beside the largest wedge otherwise.
- **Room keys route guests at check-in** (Canon): When Dante, the concierge, checks a guest in, he hands over a room key. The key is a personalized rap sheet of the guest's crimes on Earth, broken down by percentages of sin. It determines which sin wedge the guest is routed to on the ground floor. Guests whose dominant sin is envy skip the wedges and go straight into Envy's elevator up to the endless room tower.
- **Wedge size follows souls** (Canon): More souls claimed means a bigger puzzle-piece wedge. The divisions can shift between songs or during one song. Greed starts as the largest wedge in this example, but none of the shares are permanent.
- **Leveling up and the quota** (Canon): Guests sin inside a wedge and raise their sin level. When a guest reaches their quota, they go to Envy. From there, Envy sends them up to the hotel rooms.
- **Lust's upgrade trigger** (Canon): A Lust guest earns the upgrade toward Envy by doing something sleazy to a staff member, male or female, or to one of the Lust lounge's entertainers (the burlesque performers), whether it happens in a private room or in public. This is only implied, and the scene stays PG-13. Since every staff member's name tag reads Dante, a pass at a staff member is effectively a pass at the devil. The entertainers are deliberately there to tempt guests into sleazy behavior, so by design this is bound to happen.
- **Envy controls the champagne rooms** (Canon): A Lust guest who is lewd or racks up too many sins is upgraded to a private champagne room controlled by Envy. The champagne room is Envy's door, a one-way step toward Vance's core and the room tower.
- **Envy wins either way** (Canon): If a sin does its job too well and sends many guests to their quota, Vance adds puzzle-piece rooms to his center and grows larger, and that sin loses space in which to work. If a sin claims too few souls, its wedge also shrinks. The six hosts have the hardest job in the game: balancing too many souls against too few.
- **The smallest a wedge can get** (Canon): A wedge can shrink to the size of a coffee shop. That is its minimum, so every sin always keeps a place on the floor.
- **Envy's center keeps adding puzzle-piece rooms** (Canon): Vance's central section is not a neat circle. It is an irregular, lopsided cluster of mismatched, interlocking puzzle-piece rooms, drained from dark grey to black with purple accents. Envy keeps attaching new rooms wherever there is space. The cluster's growing, uneven edges press against the six wedges, and the six hosts push back as territory shifts between them and Vance. The permanent elevator bank stays inside the cluster, and thin black veins with purple accents still spread from it into the wedges. The plan shows one moment in this fight; its dashed rooms show examples of new additions.
- **Only guests perceive changes to the hotel** (Canon): When Envy adds rooms or the wedges shift during the push and pull over territory, the hotel's physical layout really changes. Whenever anything changes, everyone working in or running the hotel, including the staff and the sin hosts, and every visiting patron believes it has always been that way. Only the guests, the souls who checked in, can actually perceive the changes. Being unable to get anyone else to acknowledge what they notice adds to the guests' torment.
- **The center is closed to the other hosts** (Canon): Vance's elevator core is permanent and always stands at the center. The other hosts cannot reach it. They do not know what happens inside Envy's rooms, and Taurus remains locked out of Vance's side.
- **Envy's veins ebb and flow** (Canon): Black veins with purple accents spread slowly from Envy's entry point inside each wedge, like creeping corruption. The territory fight is a push and pull, so the veins advance and withdraw over time. They are thin veins, not huge tendrils. The smaller a wedge becomes, the larger its veins look compared with the space around them.
- **Most of the display is an illusion** (Canon): Much of the ground floor is thematic window dressing. The people shown there, such as Pride's window mannequins and the occupants of Wrath's Front-Row Cage, are not real. The illusions bait guests into sinning more and trying to prove they deserve the VIP section.
- **Gravity and space in hell** (Canon): Direction does not have to make sense in Inferno. A passage can drop downward, like Pride's glass tiles or Sloth's pillows, and still bring a guest inward or somewhere else entirely.
- **Name tags** (Canon): Every staff member wears a name tag reading Dante. The sin hosts, including Vance, are exempt and use their own names.

## The hotel tower

The Fiery Pillar rises above the center. From outside, the casino clearly has a top. Inside, its numbered hotel floors continue endlessly upward toward the heavens, and every floor holds lost souls under Vance's watch. Limbo has no hotel elevator, and no public stair leads upstairs. Most guests reach the hotel by leveling up in a sin wedge until they meet their quota and go to Envy. Guests whose Dante room key shows envy as their dominant sin skip the wedges and go straight into Envy's elevator up to the tower. There is no scheduled return trip from the rooms. A guest might someday break out, but no one has yet.

Secondary view: this side cross-section shows how the hotel tower rises above the club floor. For positions on the club floor, use the top-down plan at the start of this Page.

### Secondary diagram: hotel tower side cross-section

```mermaid
flowchart BT
    Doors["Six large exterior sin doors<br/>Envy has no exterior door"] --> Edge["Brightest outer ring: LIMBO<br/>Dante's desk (default), patron gift shops and attractions"]
    Edge -->|"Crossing into a wedge commits the soul"| Wedges["Six interlocking puzzle-piece sin wedges"]
    Edge -->|"Living visiting patrons leave"| Outside["Outside Inferno"]
    Wedges --> Illusions["Illusion displays in the VIP Envy rooms"]
    Illusions --> Core["Vance's Envy core<br/>Surveillance and hidden corridors"]
    Core --> F1["First hotel floor above the casino"]
    F1 --> F2["Numbered hotel floors"]
    F2 --> Sl["Sloth's floors (one location among many)<br/>Treadmill Lounge and drying"]
    Sl --> More["More numbered hotel rooms"]
    More --> Endless["…and the numbered floors continue endlessly inside"]

    IT["Sub-basement — Inferno IT floor<br/>Controlled by Envy · server for the digital UFC"]
    Crown["The Fiery Pillar crown<br/>The tower clearly has a top from outside"]
```

The upward arrows inside the tower follow Envy's central elevator, beside the proposed spiral stair. The crown and the sub-basement have no connecting routes drawn in the original diagram.

In the original cross-section, the ground floor is mirrored around the center: Limbo, with an exterior sin door, on the far left, then a sin wedge and its illusion displays; Vance's Envy core in the middle; then illusion displays, a sin wedge, and Limbo with another exterior sin door on the right. The ground floor grows darker from both outer edges toward the center. All seven sins share this one ground floor.

- **The only way up:** Limbo → a sin's wedge → level up → reach the quota → Envy room → Vance's core → elevator up → numbered room.
- **No return trips:** No one has broken out. Yet.
- **The reveal:** Every guest room belongs to Vance. Every route up goes through an Envy room.
- **Outside view:** The tower clearly has a top.

Schematic cross-section. The tower has a top outside; inside, its floors never end. Connections to the sub-basement are not shown.

| Hotel guests | What happens upstairs |
| --- | --- |
| Pride | Proposal: every guest waits forever for an encore and an empty audience's applause |
| Gluttony | Proposal: room service arrives under silver covers, and every plate is the same plain cracker |
| Greed | Proposal: jackpots ring in the next room all night and stop when the guest opens the door |
| Wrath | Proposal: the television replays the deciding moment, then cuts to static |
| Sloth | Canon: Sloth's guests land on their own floors upstairs. Both the Treadmill Lounge, where guests power the fans, pumps, and music, and the process that dries guests out and turns them into bud happen there |
| Lust | Proposal: the music next door starts a slow dance whenever the guest is left alone |

Paradiso imagery is part of Dante's sales pitch only. He can describe the hotel with the names of the heavenly spheres, climbing from the Moon through the planets and stars to the Primum Mobile and the Empyrean, but only to guests who have not fully stepped in yet. No one else uses those names with guests.

## Zone by zone

- **Volcano and hellscape forecourt** (Street): A Mirage-style volcano spits flame on the hour beside a painted hellscape. Around the entire exterior stand six large intro venue doors, one each for Pride, Gluttony, Greed, Wrath, Sloth, and Lust, all opening into Limbo. Envy has no street door; his own entrance is the elevators at the core. A covered drive-up (porte-cochère, proposal) drops people off outside, and the Fiery Pillar's LEDs climb from curb to crown. Landmarks: the volcano outside the building, the six large sin doors, the hellscape, the flame on the hour, the pillar of fire.
- **Dante's concierge desk (default: Limbo)** (Limbo): Default placement, easy to change: Dante's concierge desk stands in Limbo, the outer ring, along with the reception area and its furnishings. Gothic chandeliers, slots along the walls, a roulette table, and a red carpet lead to Dante's round wooden desk and bell. Nearby are the warm fountain and seven portraits, left to right: Pride, Gluttony, Greed, Envy, Wrath, Sloth, Lust. The ledger already has the guest's name. Every floor staff member wears a name tag reading Dante; the sin hosts are exempt and wear their own names. Canon: at check-in, while the guest is still waiting in Limbo, Dante hands the guest a room key. The key is a personalized rap sheet of the guest's crimes on Earth, broken down by percentages of sin. It determines which sin wedge the guest is routed to on the ground floor. Guests whose dominant sin is envy skip the wedges and go straight into Envy's elevator up to the endless room tower. Taking the key does not commit the guest; entering the assigned wedge or, for an envy-dominant guest, Envy's elevator does. Proposal: the key's floor number is the first hint that the room is somewhere upstairs; the key does not call an elevator to Limbo. Dante represents the devil and knows that Vance controls the whole hotel. Only Dante uses names and imagery from Paradiso, and only with guests who have not fully stepped in yet, including those still waiting in Limbo. Landmarks: the round desk, the bell, the warm fountain, the seven portraits, the ledger, the red carpet, the room key.
- **Limbo, the outer ring** (Limbo): The outer ring is like Limbo, the last ring before committing your soul. Limbo echoes Dante's First Circle. It is the brightest, most colorful band, running around the whole floor just inside the outer walls. Guests can wait here to be helped and walk all the way around. Each of the six exterior sin doors opens into this ring. Dante's room key determines which wedge a guest is routed to, based on their sin percentages, and stepping through the inner door into that wedge commits the guest's soul. Gift shops and attractions entertain living visiting patrons, who come and go freely. Landmarks: the bright colored walls, the full circle, the waiting area, the patron gift shops and attractions, the six exterior sin doors, and the inner doorways into each wedge.
- **Dante's Private Tour** (Limbo): Starts behind a rope with a velvet cord and a little gold. Proposal: the endless tour circles Limbo, passing Dante's desk and the same brass doors, the same red carpet, and the same warm fountain. Living visiting patrons can leave through Limbo's gift shops. A committed guest who follows the signs to leave is sent through Pride's gift shop beside Envy's door. This public loop does not lead into the hotel tower. Landmarks: the velvet cord, the little gold at the rope, the brass doors, the marked exit.
- **Pride — Lord Alistair Pavo, peacock** (Wedge): Pride's own large exterior door opens into Limbo, and crossing from Limbo into the Pride wedge commits the guest. The wedge holds the dance club. Crimson silk rope, a bouncer, marble walls lined with gold-leaf mirrors, a chandelier, and glowing checkered light-up tiles. The Spotlight Pedestal is the brass ring under the chandelier; one tap of the golden scepter sinks a guest through the light-up floor. The guest drops downward and still arrives on Vance's side, because direction works differently in hell. Dante's downward elevator from his first voice capture still exists alongside Envy's separate elevator bank up to the hotel. Vance's locked VIP door is bolted into the marble wall. Landmarks: the crimson silk rope, the gold-leaf mirrors, the chandelier, the brass ring, the glass tiles, the downward elevator.
- **Pride's gift shop and the guest exit trap** (Exit): Pride's gift shop sits at the inner end of the Pride wedge, directly beside Envy's door, far from the exterior doors and the patron gift shops in Limbo. Committed guests never leave. Every guest who tries to leave must go through this gift shop. After buying their souvenirs, they walk straight into Envy's waiting arms. Living visiting patrons use the separate gift shops in Limbo and can actually leave. Pride's shop has a glass front, exclusive couture, an expensive bronze bust, and the Couture Rack. The apparent mannequins displayed in its windows are illusions that entice other guests to seek VIP treatment. Landmarks: the gift shop glass, the Couture Rack, the bronze bust, the Exit sign, Envy's door beside it.
- **Gluttony — Baron Balthazar Swine, pig** (Wedge): Steaming brass trays down a white corridor, silver tongs, chandelier light, a marble floor, a silver cart of tarts, and crystal glasses. At the back are the pantry and Vance's locked VIP door, opened with brass keys, leading to the unnamed back chamber. The back chamber has not been named yet. Landmarks: the white corridor, the brass trays, the silver cart of tarts, the pantry, the brass keys.
- **Greed — Sterling Pica, magpie** (Wedge): The Gilded Vault is the largest wedge in the opening example. Green felt tables, dice, brass rails, coin cages, scales, and a floor bell. Every chip is precious metal set with gems, and nobody carries one out to the street. Gilded winner statues stand by the rope. Heavy gold doors at the back open onto a blank stone wall, behind which are the Golden Touch Suite and the High-Limit Vault. Landmarks: the green felt, the brass rails, the coin cages, the scales, the floor bell, the winner statues, the gold doors, the warm heavy chips.
- **Wrath — General Taurus Minos, bull** (Wedge): Irish sports pub and pit: sticky dark wood, a packed pint rail, taps, spilled stout, darts, a pool rack, and fighting screens on every wall. Taurus rings the Pit Bell and locks the bar door, but he is locked out of Vance's side himself. The Front-Row Cage is a ground-floor display: the people in it are illusions that tempt boasters, who say “I could beat him,” to prove they belong in the VIP section. The digital UFC is a separate thing, running on a server in the sub-basement IT floor that Envy controls. A Wrath guest goes to Envy upon reaching their quota. Landmarks: the Pit Bell, the pint rail, the dart board, the pool rack, the fighting screens, the Front-Row glass, the shiny gold pass.
- **Sloth — Lord Barnaby Bradypus, sloth** (Wedge): Dim amber light, hookah hoses, plush booths, sweet green smoke, warm tea on a tray, an hourglass, and a Do Not Disturb plaque. The angled Deep Sleep Suite is visible from the lounge. Guests who sink into its pillows seem to fall downward, but direction is unreliable in hell. Real guests go to Envy when they reach their quota. On Sloth's floors upstairs, they find both the heat-lamp Treadmill Lounge, which powers the fans, pumps, and music, and the process that dries guests out and turns them into bud. Canon: Barnaby expertly designed his traps, such as the sinking pillows, so he gets to relax, smoke, and watch people fall through them. Vance envies him for this: Vance has the most power in the hotel, but he hates how it works because he is always the busiest and has to keep working nonstop to make everyone envy him. Landmarks: the amber haze, the hookah hoses, the hourglass, the sleeping mask, the Do Not Disturb plaque, the pillows.
- **Lust — Lady Vivienne Vulpes, fox** (Wedge): Red curtains and a band that plays slow; Vivienne's velvet suites and her Suite Keycard. Kept PG-13: velvet, candlelight, perfume, a slow horn. Canon: a Lust guest earns the upgrade toward Envy by doing something sleazy to a staff member, male or female, or to one of the Lust lounge's entertainers (the burlesque performers), whether it happens in a private room or in public. This stays PG-13 and implied. Every staff name tag reads Dante, so a pass at a staff member is effectively a pass at the devil. The entertainers are deliberately there to tempt guests into sleazy behavior, so by design this is bound to happen. Canon: Envy controls the private champagne rooms. Being lewd or racking up too many sins earns an upgrade to one, which is Envy's one-way door toward Vance's core and the room tower. See the Lust and Envy's champagne rooms section. Landmarks: the red curtains, the slow band, the velvet suites, the Suite Keycard, the champagne-room doors.
- **Envy — Vance Camilo, chameleon** (Center): Vance's hub is an irregular, lopsided cluster of mismatched, interlocking puzzle-piece rooms, dark grey to black with purple accents. It keeps adding rooms wherever it can fit them, pressing into the six wedges as the sins fight over territory. Hidden corridors between these rooms join all the VIP Envy rooms to the permanent elevator bank. A blind wall stands right behind every Envy door, and Vance or his minions always step out to usher upgraded guests inside. From the surveillance room, Vance watches every wedge through his spyglass, wearing his eye-studded purple cloak. The deeper a guest goes, the less color remains. Guests whose room key from Dante shows envy as their dominant sin skip the six wedges and go straight into Vance's elevator. The other hosts cannot enter his center. They fight him for territory, thinking he does the same job they do. Canon: Vance has the most power in the hotel, but he hates how it works, because he is always the busiest. He envies Lord Barnaby Bradypus, who gets to relax, smoke, and watch people fall through his expertly designed traps, such as the sinking pillows. Vance, meanwhile, has to keep working nonstop to make everyone envy him. This is hell, so no one can be happy, not even him. Canon: Vance knows he is on the heavy side of the treadmill, a callback to Sloth's Treadmill Lounge, where guests on treadmills power the fans, pumps, and music. That level of control over the torture takes perfect planning and coordination. The disinterest he shows the other sins is really stress: he has no time to talk, even though he would actually like to. Canon: the other sins mistake his aloofness for arrogance or scheming, when it is really overload and a lonely wish to connect. Canon: Vance knows everything from watching everyone as he deals with them. His surveillance core, the casino's eye in the sky, lets him see everything the other sins do, even in the bathrooms; keep this implied and PG-13, with a knowing wink. When he does talk to someone, he comes across as judgmental and creepy, because his stress never leaves him time for a real conversation that would build a relationship, yet he already knows far too much. He would still like to connect, though he never says so, and all that context without any rapport is exactly what makes him unsettling whenever he tries. Landmarks: the blind wall, the silent coats, the bolted door, the spyglass, the eye amulet, the secret ledger, the ring of screens, the black veins edged in glowing purple.
- **Envy's elevator bank** (Center): Vance always controls the elevators up to the hotel, at the very center beyond his surveillance room. Unlike the other six sins, Envy has no door from outside: these elevators are Envy's own entrance. Guests whose Dante room key shows envy as their dominant sin come straight to these elevators after check-in, skipping the six wedges. Entering the elevator commits their souls. The numbered floors continue endlessly, so there is no last hotel floor. The brass finish of this elevator bank remains a proposal. Landmarks: the elevator doors, the floor indicator counting upward, another floor above.
- **Dante's downward brass elevator** (Passage): The brass elevator from Dante's first voice capture, which only goes down, still exists. Like Pride's drop beneath the glass tiles, it descends through a hell where direction does not have to make sense. It exists separately from Envy's elevator bank, which remains the only elevator route up to the hotel. Landmarks: the brass doors, the downward indicator, the closing doors.
- **Spiral stair (proposal)** (Center): The spiral stair wraps around Envy's elevator bank and starts inside Vance's core. It climbs the tower and serves Vance and his minions. Neither the stair nor the elevators has a public door to Limbo or the six public venues. Landmarks: the grey spiral, the iron rail, the landing beside each numbered hallway.
- **The Fiery Pillar guest rooms** (Tower): From the street, LEDs make the whole tower look like a pillar of fire, and the building clearly has a top. Inside, the numbered hallways continue through endless floors, all monitored from Vance's center. No one has a return trip scheduled, and although a breakout is possible, it has never happened. Proposal: the interiors continue the colorless grey of his core, leaving the bright exterior as the only cheerful part. Landmarks: the room key, the numbered door, the long grey hallway, the view of the Strip.
- **Inferno IT floor** (Sub-basement): Envy controls the Inferno's IT floor in the sub-basement. The digital UFC shown to Wrath's guests runs on a server here. The ground-floor Front-Row Cage remains separate bait filled with illusions. Landmarks: the server racks, the blinking status lights, the digital UFC running on a screen.

## Lust and Envy's champagne rooms

### Settled canon and tone

Canon: Lady Vivienne Vulpes, a fox, runs Lust as a burlesque lounge. Envy controls the private champagne rooms. A guest who is lewd or racks up too many sins earns an upgrade to one, and that room is Envy's door: a one-way step toward Vance Camilo's core and the room tower. The earlier Lust trigger still applies: a guest makes a sleazy move on a staff member or entertainer, male or female, in private or in public. The entertainers are there as bait, so it is bound to happen.

Canon tone: Lust is all tease and innuendo, using a PG-13 wink and a nudge to suggest the adult side without showing or describing anything explicit. The curtain, the feather fan, and the fade to black do the work. The champagne room keeps that coy manner only until the door closes. When Vance's mask drops, the Envy track turns blunt and direct. Venue (888, 2026-12-29): Lust is both a burlesque show and a strip club. 888 confirmed the rest of this section as canon on 2026-12-29 and cut the Whirlwind Room; the champagne room is Lust's only Envy door.

### Lust's wedge, from Limbo inward (Canon, 888 2026-12-29)

From Limbo, guests hear Vivienne's slow horn and see red curtains stirring in the doorway of Lust. Crossing that doorway commits the soul. The wedge runs from Vivienne's bright, rose-red show floor to dimmer, more exclusive tiers at the back, each one promising a little more privacy than the last.

| Area | What guests find |
| --- | --- |
| Vivienne's burlesque main stage | A horseshoe stage inside the red curtains, with Vivienne's slow band tucked beside it. Adult showgirls descend a gilded staircase in towering feather headdresses, sequins, and long gloves, and adult male and female performers trade winks with the front row. Fan dancers open and close huge ostrich-feather fans, always one beat too early or too late. A performer peels off a single glove over an entire verse, while the sign reads: "Look all you like. The gloves stay in the room." Vivienne hosts from the wings with a fox-tail fan and a raised eyebrow. |
| Illusory audience and companions | Much of the crowd is window dressing: glamorous couples in the booths, admirers waving at the stage, and familiar-looking strangers leaning against the bar are illusions that bait guests into sinning and wanting the VIP section. They laugh a little too late and repeat the same toast. Vivienne's entertainers and staff circulate among them. Every staff name tag reads Dante; Vivienne and the other sin hosts wear their own names. |
| The Concierge of Desire | A small rosewood booth half-hidden by a beaded curtain, staffed by another Dante. Guests whisper what they want through a brass speaking tube, and the concierge answers, "Discretion is included, sir. Or madam. Everything else is extra." The concierge arranges introductions to adult companions for dinner, dancing, or a show, borrowing the look of a legal escort service that sells time and company only. A card on the booth reads: "Companionship by the hour. The hour never ends." This booth is separate from Dante's main concierge desk in Limbo. |
| Velvet-rope VIP tier | A crimson rope separates the main floor from raised booths and satin cabanas around an indoor pool, where illusory pool-party guests lounge under artificial moonlight. The doorman lifts the rope only after glancing at the guest's VIP tab. Booths carry a minimum spend, paid in sins, and nobody reads the fine print. |
| Bottle-service parade | Servers carry champagne through the lounge in a procession of sparklers and feather fans, making sure the whole floor sees who ordered it. The bigger the bottle, the more attention the guest gets. Every bottle goes on the guest's VIP tab. |
| Vivienne's velvet suites and the Fox Den villa | Vivienne's Suite Keycard opens her velvet suites: candlelit sitting rooms for private performances and conversations. Deeper in, the Fox Den gives invited guests the feel of a high-roller villa, with a private butler, silk curtains, a plunge pool, a balcony overlooking the stage, and a record player that never needs changing. Vivienne chooses who gets in. The Fox Den is still Lust's territory, and the champagne rooms beyond it belong to Envy. |

### The VIP tab and the upgrade (Canon, 888 2026-12-29)

Each Lust guest gets a satin folio when they enter, with the words "Compliments of Lady Vivienne." This is the VIP tab, Lust's form of the sin meter. The first drink and the first compliment are free. After that, every flirtation that turns greedy, every bottle, and every wish whispered to the Concierge of Desire adds a line. The tab shows no prices, only new privileges.

| Tab level | How the lounge presents it | What it really does |
| --- | --- | --- |
| Front row | A performer singles the guest out, and an admiring illusory crowd urges them closer | Opens the tab and raises the guest's sin level a little |
| Behind the rope | The guest is waved into the VIP booths and told there is a small minimum to spend | The minimum pushes the guest to keep sinning to hold the seat |
| Villa guest | A Suite Keycard or an invitation to the Fox Den, with a personal butler and bigger bottles | Moves the guest to the inner end of Lust, where Envy's thin veins are easiest to see |
| Private champagne room | "The house has something even more private for you, darling." | The guest has reached the quota and passes to Envy |

A guest does not have to pass through every level. A sleazy move on a staff member or entertainer, or any other lewd act that qualifies, closes the whole tab at once, wherever the guest is standing. Accumulating enough smaller sins reaches the same quota gradually.

The invitation: the band drops to a single held note. A server arrives with a silver tray holding a chilled champagne flute and a velvet key tied with a red ribbon, and sets it down without a word. Vivienne, or a performer, leans in and says, "You've been very persuasive. Shall we continue this somewhere quieter?" The guest thinks the key is a new luxury version of Vivienne's Suite Keycard. It opens only the champagne room.

### Inside Envy's champagne room (Canon, 888 2026-12-29)

The champagne room sits at the inner boundary between Lust and Vance's core. Outside, the door is upholstered in Lust's red velvet and shaped like a puzzle piece. As with every Envy door, a blind wall stands just inside, here faced in smoked mirror, and Vance or one of his minions steps out to usher the guest in.

For the first few seconds the room still looks like Lust: a curved velvet sofa, an ice bucket, two flutes, and a feathered silhouette dancing behind a screen. Then the door bolts. The red drains from the velvet to grey and then black, leaving thin purple edges. The silhouette behind the screen dissolves, because it was an illusion. Every wall is mirrored, and the reflections show the glamorous companions the guest thought were waiting for them turning instead to other guests.

Vance has been in the room the whole time, his scales matched to the red upholstery. His color shifts to black and purple as he drops the act. He stops speaking in hints.

The turn in tone: Lust whispers, suggests, and leaves the rest to the imagination. Envy says it outright. Vance holds up the VIP tab and reads the total plainly: "You wanted to feel chosen. I counted every move. Now you're mine." The music cuts from the slow horn to a hard, direct beat.

One mirror splits down the middle and slides apart to reveal a hidden elevator with a chameleon inlaid in its doors. It carries the guest inward to Vance's core, where the hidden corridors meet his permanent elevator bank, and the guest goes up to the endless room tower. The champagne-room door does not open back onto Lust. If the hidden elevator seems to go down or sideways first, hell's disregard for gravity and space still brings the guest to the core.

### The champagne rooms and the fight for the floor (Canon, 888 2026-12-29)

When Vivienne claims souls, Lust grows. When those souls reach their quotas and leave through the champagne rooms, each transfer feeds Vance, and he can attach a new champagne room to his irregular core as another puzzle piece, taking that space from Lust. Vivienne therefore has to keep her lounge tempting without sending too many guests past the rope. If she holds everyone back and claims too few souls, Lust shrinks anyway.

Vivienne fights Vance over the boundary, believing he is only competing for territory the way she is. She cannot enter his center and does not know what happens inside the champagne rooms. She sees her best guests being welcomed into what looks like a finer lounge.

Envy's thin black veins, edged in purple, creep slowly out from the champagne-room doors into Lust, following curtain seams, the grout between dance-floor tiles, and the edges of the stage. They advance and withdraw with the push and pull between the hosts. When Lust shrinks toward the size of a coffee shop, the veins themselves do not grow thicker; they look larger because so little of the red lounge remains around them. When Lust gains ground, the red curtains spread back over the floor while the veins ebb and flow.

Only guests notice a new champagne room appearing. Staff, Vivienne, and visiting patrons believe it has always been there.

### Song hooks for Lust and the champagne room (Canon, 888 2026-12-29)

- **One glove per verse** (Hook 1): Lust side, coy: verse one opens on a fan dancer behind the red curtains; verse two moves past the velvet rope with the bottle-service parade. Chorus: "Take it slow, darling, don't you peek / A little feather falls and tickles your cheek." Envy turn, direct: the slow horn stops when the champagne-room door bolts, and Vance sings, "The fan is down. The show is done. / You signed, you sinned, and now you're gone." Use the bolt as the exact point where the lyric and the beat change.
- **Everybody's name is Dante** (Hook 2): Lust side, coy: the guest flirts their way from the front row to the villa, meeting a different charming stranger in every booth, and every name tag reads Dante. Keep the refrain playful: "Funny, I keep meeting you / Have you got a twin or two?" Envy turn, direct: in the mirrored champagne room, drop the double meanings. Vance tells the guest outright that the companions were illusions, the invitations were bait, and the elevator goes one way.
- **Put it on my tab** (Hook 3): Lust side, coy: the guest keeps signing the satin folio at the Concierge of Desire, convinced each new line buys something better. The chorus stays light: "Pour another, pull the curtain / Say the word and I'll be certain." Envy turn, direct: Vance reads the final bill in plain words and names the payment, the guest's soul. End on a last glimpse of Lust from the mirror: Vivienne's red lounge is smaller, and Envy's thin veins run along its curtains. An Envy track can start at the reveal and use Lust's old chorus as a taunt.

### Real Las Vegas behind the Lust design

- Law, checked December 29, 2026: prostitution is illegal in Clark County, which includes Las Vegas. Licensed escorts sell companionship, and outcall entertainers are sent to rooms for entertainment; neither license permits paid sex. Legal brothels operate only in some rural counties. Sources: [NRS 244.345](https://law.justia.com/codes/nevada/chapter-244/statute-244-345/), [City of Las Vegas escort contracts](https://lasvegas-nv.elaws.us/code/coor_title6_ch6.36_artii_sec6.36.060), [Clark County outcall findings](https://clarkcounty-nv.elaws.us/code/coor_title6_ch6.140_sec6.140.010), [The Nevada Independent on brothels](https://thenevadaindependent.com/article/sex-workers-at-a-nevada-brothel-are-making-headlines-how-much-do-you-know-about-the-industry).
- Shows: Strip revues tease through close seating, props, music, comedy, and audience interaction. The Folies Bergère at the Tropicana made feathered showgirls a Las Vegas staple from 1959 to 2009. Sources: [Caesars on X Burlesque](https://www.caesars.com/flamingo-las-vegas/shows/x-burlesque/), [FOX5 on Fantasy](https://www.fox5vegas.com/2026/10/15/fantasy-marks-27-years-luxor-with-new-numbers-charity-calendar/), [Stage and Cinema on Absinthe](https://stageandcinema.com/2024/09/11/absinthe-superfrico-caesars-palace/), [Glamour on Magic Mike Live](https://www.glamourmagazine.co.uk/article/magic-mike-las-vegas-show), [The Hollywood Reporter on the Folies Bergère](https://www.hollywoodreporter.com/lifestyle/arts/the-first-showgirls-folies-bergere-las-vegas-1236084088/).
- Clubs: gentlemen's clubs move guests from the main floor to reserved tables, skyboxes, and private rooms charged by the song or by time. Sources: [Sapphire VIP spaces](https://sapphirelasvegas.com/skyboxes/), [AIRSTRIP on champagne rooms](https://www.airstriplasvegas.com/airstrip-news/what-is-a-champagne-room-las-vegas), [Clark County erotic dance rules](https://clarkcounty-nv.elaws.us/code/coor_title6_ch6.160_sec6.160.110).
- High rollers: casinos reward big spenders with hosts, comps, private villas, and theatrical bottle service; cabanas and VIP tables carry minimum spends. Sources: [Las Vegas Review-Journal on high rollers](https://www.reviewjournal.com/business/casinos-gaming/from-private-jets-to-box-seats-las-vegas-casinos-take-care-of-high-rollers-3203304/), [Las Vegas Review-Journal on dayclubs](https://www.reviewjournal.com/business/tourism/why-dayclubs-make-millions-for-las-vegas-hotel-casinos-3831434/).

## Sin profiles (proposed)

PROPOSED: all seven profiles below are awaiting 888's approval. They follow his direction: like the villains of Batman: The Animated Series, these characters are villains because they were put here to do a job and have to do it correctly, but they are still people. Past lives are optional hints. All six other hosts also envy Vance, and this is hell, so none of the seven can be happy.

### Pride — Lord Alistair Pavo (PROPOSED)

- **Job and code:** Runs the dance club and the gift shop beside Envy's door; every guest should feel magnificent, and he never breaks his composure.
- **Underneath:** Perhaps he was overlooked before he came here, or was loved only when performing.
- **Secretly envies:** Vivienne, who draws every eye without trying, and Vance's rooms inside his marble walls.
- **Irony:** Vivienne envies the respectful distance he gets; the more perfect his show, the fewer people ever know him.
- **BTAS touch:** After hours, he asks his gold-leaf mirror whether anyone would clap for him in an old coat.
- **Song hook:** Look at me, look at me, anyone, please / I've a thousand reflections down on their knees.

### Gluttony — Baron Balthazar Swine (PROPOSED)

- **Job and code:** Overfeeds guests at his five-star buffet; unhurried and proud of his kitchen, he refuses to leave any plate empty.
- **Underneath:** He may once have gone hungry, or cooked for someone he could only reach through food.
- **Secretly envies:** Vance's still-unnamed back chamber, and the rowdy friendship in Taurus's pub.
- **Irony:** Taurus envies his gentle care; feeding guests more only sends his dinner companions away.
- **BTAS touch:** He saves one simple tart for a guest, something plain that reminds him of home.
- **Song hook:** Sit, my dear, there's room for one more / I'll feed you till you can't reach the door.

### Greed — Sterling Pica (PROPOSED)

- **Job and code:** Runs The Gilded Vault; every bet is recorded, every debt is paid, and no chip leaves the building.
- **Underneath:** He might have lost everything once, or grown up with too little to share.
- **Secretly envies:** Vance's rent-free suite and closed books, and Barnaby, who seems to need nothing.
- **Irony:** Barnaby envies Sterling's restless drive; every chip Sterling wins leaves him more afraid of losing it all.
- **BTAS touch:** Behind his hoard, he keeps one worthless trinket polished, and can't bring himself to price it.
- **Song hook:** One more chip and I'll be fine / One more chip and it all stays mine.

### Wrath — General Taurus Minos (PROPOSED)

- **Job and code:** Stirs up brawls in his Irish sports pub and pit; he insists on face-to-face challenges and respect for a fair opponent.
- **Underneath:** He could be carrying guilt over someone he failed to protect, or only knew how to speak through anger.
- **Secretly envies:** Vance, whose side is locked to him and whose server runs the digital UFC, and Balthazar's caring way.
- **Irony:** He wants real opponents and friends, but each fight he starts drives everyone further away.
- **BTAS touch:** After last call, he helps a bruised regular up and pours them both a quiet pint.
- **Song hook:** Ring that bell and lock that door / I only know how to love through war.

### Sloth — Lord Barnaby Bradypus (PROPOSED)

- **Job and code:** Smokes in his hookah lounge while guests sink into his expertly designed pillows; a perfect trap needs no further effort.
- **Underneath:** He may once have worked past exhaustion, or stopped trying after a disappointment.
- **Secretly envies:** Vance's power and importance, and Sterling's restless ambition.
- **Irony:** Vance envies his ease, but building a life where nothing needs doing left him too numb to enjoy it.
- **BTAS touch:** He turns his hourglass over, then realizes he no longer knows what he was waiting for.
- **Song hook:** Sink a little deeper, let the smoke roll by / I've done so much nothing, I forgot the why.

### Lust — Lady Vivienne Vulpes (PROPOSED)

- **Job and code:** Runs the burlesque lounge; she never shows everything, because the best part stays behind the fan.
- **Underneath:** She might once have been desired by many and listened to by none.
- **Secretly envies:** Vance's champagne rooms, and Alistair, whose admirers keep a respectful distance.
- **Irony:** Alistair envies her allure; the better she plays the fantasy, the less anyone sees her.
- **BTAS touch:** Backstage after the audience leaves, she lowers her velvet fan and dances one slow song alone.
- **Song hook:** Come a little closer, slowly, if you can / You've never met the woman behind this fan.

### Envy — Vance Camilo (PROPOSED)

- **Job and code:** Coordinates every torture and collects every soul; he runs his post by the book and locks every bolt to code.
- **Underneath:** He could once have been the person everyone relied on and nobody invited to stay.
- **Secretly envies:** Barnaby, who relaxes and smokes while his traps work, though Barnaby envies Vance's power.
- **Irony:** On the heavy side of the treadmill, he knows too much; every attempt to connect sounds creepy and judgmental.
- **BTAS touch:** He watches six hosts laugh together on his screens and rehearses a hello he never has time to say.
- **Song hook:** I know what you hide behind every door / I'd tell you mine, if I just had time for more.

### What these profiles take from Batman: The Animated Series

- Make the gimmick an emotion: Bruce Timm turned Mr. Freeze's ice into grief, and said even a silly villain like the Mad Hatter gains from genuine human feeling. Sources: [Vulture oral history](https://www.vulture.com/article/oral-history-batman-the-animated-series.html).
- Give each villain one coherent motive, and dignity in how they carry it: Freeze wants to revive his wife, and Paul Dini built "Heart of Ice" backward from the moment Freeze finally breaks down. Sources: [Paul Dini interview, CBR](https://www.cbr.com/paul-dini-talks-spielbergs-influence-redefining-mr-freeze-more/).
- Show a private relationship or object that reveals the person underneath: Clayface had someone who cared for him, and the sight of his former performances unravels him. Harley Quinn and Poison Ivy gained depth through their friendship. Sources: [Vulture on Feat of Clay](https://www.vulture.com/article/batman-the-animated-series-feat-of-clay-behind-the-scenes-interviews.html) · [Harley and Ivy oral history](https://www.yahoo.com/entertainment/harley-quinn-poison-ivy-batman-animated-series-155135937.html).
- Keep the villain a villain: understanding where the hurt came from doesn't excuse the harm, as Clayface's treatment of the person closest to him shows. Sources: [Vulture on Feat of Clay](https://www.vulture.com/article/batman-the-animated-series-feat-of-clay-behind-the-scenes-interviews.html).

Applied to Inferno, each sin becomes its host's distorted way of caring, working, or protecting themselves, which also makes each host a dark mirror of the guests they tempt.

## How to use this in a song

- **Reading your own rap sheet at check-in**: The guest passes through one of the six large exterior doors into Limbo and waits to be helped → Dante rings the bell and slides a room key across his round desk → the guest reads their own crimes on Earth, broken down into percentages of sin. Each verse covers one sin on the key, and the chorus asks Dante where the guest is headed. End with the percentage that decides the route, and hold the last moment in Limbo before the guest commits: stepping into a bright wedge, or, if envy tops the list, stepping into Envy's elevator.
- **Waiting in Limbo**: Any of the six large exterior doors → the brightest, most colorful ring of Inferno → the guest waits to be helped while Dante offers Paradiso imagery → the guest can still walk a full circle past all six inner doors → build the song around that threshold → the final note is the step through one door into a wedge → or, for an envy-dominant guest, into Envy's elevator.
- **A visiting patron goes home**: A living visitor enters through any sin's large exterior door → Limbo → gift shops and attractions → the visitor buys souvenirs and walks back outside, free to come and go → cut to a committed guest deeper inside who follows the signs out through Pride's gift shop → Envy's door → elevator up.
- **Dante's tour track**: The pillar of fire, with its clear top against the sky → the volcano and hellscape → walk around the outside past the six large sin doors → through one door into Limbo → the red carpet → the round desk and bell, where Dante knows exactly who owns the hotel and hands over the guest's room key, a rap sheet of sins by percentage that determines where the guest goes → Dante describes the rooms with the names of Paradiso to a guest who hasn't fully stepped in → the seven portraits → walk around bright Limbo past the patron gift shops and every colored doorway → cross into the interlocking sin wedge named by the room key, committing the guest's soul.
- **The Private Tour loop**: The velvet cord → the brass doors → the red carpet → the warm fountain → one full turn of Limbo. Keep this route in the brightest outer band and repeat the same landmarks each verse. On the final turn, contrast living visiting patrons buying souvenirs and leaving through a Limbo gift shop with a guest standing at a sin's inner door, about to commit.
- **A guest tries to leave**: A committed guest watches living visiting patrons shop freely in distant, bright Limbo → the guest turns away from the tables and follows the exit signs inward → the colors fade → Pride's gift shop glass → buy a souvenir at the Couture Rack beside the illusory mannequins → walk out with the shopping bag → Envy's door is right there → Vance's waiting arms → elevator up.
- **A guest upgraded in Greed**: Volcano → Greed's large exterior door → wait in Limbo → Dante's desk and the room key, whose sin percentages route the guest to Greed → step out of Limbo into Greed's puzzle-piece wedge, committing the soul → green felt → the floor bell and winner statues → each bet raises the guest's sin level until the quota is reached → gold doors and the blank stone wall, where the gold has turned grey → Golden Touch Suite → High-Limit Vault → Vance's spyglass in the dark center → elevator up → a numbered room.
- **A guest upgraded in Pride**: Pride's large exterior door → Limbo, where the guest waits for Dante and is not yet committed → cross into Pride, committing the soul → crimson silk rope → gold-leaf mirrors → brass ring under the chandelier → the guest reaches their quota → one tap of the scepter → down through the light-up tiles, or down in Dante's brass elevator → the impossible descent ends on Vance's side → colorless hidden corridor → Envy's elevator up → a numbered room.
- **A guest upgraded in Gluttony**: Gluttony's large exterior door → Limbo, where the guest waits for Dante and is not yet committed → cross into Gluttony, committing the soul → white corridor → steaming brass trays → silver cart of tarts, one plate after another → the quota is reached → dim pantry → Vance's door and brass keys → unnamed back chamber → dark center → elevator up.
- **A guest upgraded in Wrath**: Wrath's large exterior door → Limbo, where the guest waits for Dante and is not yet committed → cross into Wrath, committing the soul → pint rail → fighting screens, fed by the server in Envy's sub-basement → the illusions in the Front-Row Cage → “I could beat him” → shiny gold pass → the quota is reached → Envy's door → dark center → elevator up. Cut away for a bridge to the server racks below.
- **A guest upgraded in Sloth**: Sloth's large exterior door → Limbo, where the guest waits for Dante and is not yet committed → cross into Sloth, committing the soul → amber haze → hookah hoses → hourglass → the quota is reached → sink down into the pillows of the Deep Sleep Suite → wake upstairs in Vance's hotel → the Treadmill Lounge powering the fans, pumps, and music → dry out and become bud.
- **A guest upgraded in Lust**: Lust's large exterior door → Limbo, where the guest waits for Dante and is not yet committed → cross into Lust, committing the soul → red curtains → slow band → velvet suites → Suite Keycard → the guest makes a sleazy pass (only implied) at a staff member (male or female), whose name tag reads Dante, or at one of the Lust lounge's entertainers (the burlesque performers), in a private room or in public, or otherwise racks up too many sins; the entertainers are deliberately there to tempt guests, so by design this is bound to happen → champagne flute and velvet key (proposal) → Envy's private champagne room, where the coy Lust tone gives way to Envy's direct reveal → dark center → elevator up.
- **Turf war between wedges**: Pride and Wrath meet where their puzzle pieces lock together. Each time one host wins a soul, its edge shifts and its color spills into the neighboring piece. Write this as a contest anywhere in the middle of the floor: any two neighboring hosts can move their shared boundary. End the verse by showing that both hosts' latest souls reached their quotas and are already riding Vance's elevator.
- **Too many or too few**: A host starts with a wedge the size of a coffee shop and works to attract souls → the wedge grows with every new guest → the host succeeds too well, and waves of guests reach their quotas and go to Envy → Vance's center grows while the host's wedge shrinks again. Make the chorus about holding the exact middle, while Vance wins in either case.
- **The house always wins**: Sterling watches his golden Gilded Vault grow, then leads the other hosts inward to fight Vance over territory. The light and color fade as they go. They never enter Vance's center. They accuse him of stealing customers, believing he runs a business like theirs, while the listener sees Vance's secret ledger: every name from all six wedges is already written there.
- **Black and purple veins ebb and flow**: A guest lying on Barnaby's pillows watches thin black veins with purple accents creep slowly from Envy's entry point through Sloth's lounge, or another guest sees them creep along Vivienne's red curtains and drain them to grey. The hosts insist the veins have always been there. Over the verses, the veins advance and withdraw as the hosts push and pull over territory. In the final verse the wedge is as small as a coffee shop, and the same thin veins now seem to cover much of it.
- **That hallway wasn't there yesterday**: A guest swears a hallway wasn't there yesterday. Every staff member wearing a Dante name tag insists the hallway has always been there, and the visiting patrons agree. Start with the guest mapping the six wedges, then show Envy adding another puzzle-piece room and a wedge shifting beneath the guest's feet. Repeat the same route in each verse with one room or corridor moved, and end with the guest standing alone in the new hallway, the only one who remembers the old floor.
- **The first breakout**: A numbered room upstairs → another endless floor → the guest checks every door and finds no return trip → the song imagines the first escape. Nobody has broken out yet, so this can be written as a plan, a rumor, or a future event.
- **Envy's capstone track**: The dark center → a full circuit of the hidden corridor, visiting each wedge's back door → ride Envy's elevator upward → the indicator keeps climbing past every number → outside, the Fiery Pillar still ends at its crown. The final verse reveals that every floor of the Fiery Pillar belongs to Vance.
- **Vance watches Barnaby from the surveillance room**: Proposed song hook: Vance stands in his surveillance room, still working to make everyone envy him. Through his spyglass, he watches Lord Barnaby Bradypus lounge in the amber haze, calmly smoking his hookah while guests sink into the pillows and fall through his traps. Alternating verses contrast Vance's restless work with Barnaby's stillness. Barnaby's lazy taunt plays as a refrain or bridge, and the final chorus lands on the rule of Inferno: this is hell, so no one can be happy, not even the winner.
- **Vance had no time to talk**: Proposed song hook: one of the sins walks away after Vance brusquely ends their conversation, convinced he is too arrogant to bother or is plotting something. Vance watches them go, wishing he had a moment to talk, then turns back to the screens to keep coordinating the torture.
- **Vance already knows**: Proposed song hook: Vance tries to say hello and opens with “Barnaby, you were humming my tune in the restroom this morning, and you were flat,” leaving Barnaby staring as Vance hurries back to his screens.

## What real casino design does

- **The maze: Bill Friedman** (New Yorker): Friedman studied more than eighty Nevada gaming halls and set out thirteen rules: low ceilings beat high ones, a maze of slots beats long straight aisles, the gambling equipment is the décor, and gaming should start within ten feet of the entrance. No clocks or windows, so players lose track of time. The rest of the hotel existed to funnel people through the gaming floor.
- **The playground: Roger Thomas and Steve Wynn** (New Yorker): Starting with Bellagio (1998), Thomas broke those rules on purpose: soaring ceilings, clear sight lines, skylights, antique clocks, flowers, and a Chihuly glass sculpture in the lobby instead of penny slots. The idea was that relaxed guests bet more.
- **What the research found** (New Yorker): Karen Finlay's 360-degree video experiments, reported in 2012, found people in Thomas-style rooms felt more restored and wanted to gamble more; she called them “adult playgrounds,” where gamblers stay longer, feel better, and bet more. The maze still works as a trap, but it kept other tourists away.
- **Routing guests through gaming** (UNLV · New Yorker): A UNLV architecture study notes guest towers sit over the casino with elevators centralized on the main level, so guests walk through the casino between the entrance and their rooms. At the Mirage, guests were drawn by the volcano, then led along a walkway straight to the cashier at the center of a dark, labyrinthine casino.
- **Landmarks and wayfinding** (UNLV): The same UNLV study lists floor material, lighting, changes in ceiling height, and signage as the four things that let guests navigate the Wynn floor, and calls a street-visible attraction the resort's “visual spectacle.” Open floors let guests cut their own shortcuts and give surveillance a wider view.
- **High-limit rooms** (WATG · Wikipedia): High-limit rooms are set apart as VIP spaces. One recent example, Bally's Kansas City, put its high-limit room on a mezzanine overlooking the main floor, with brass, a private bar, and varied ceiling heights. The Venetian's premium Paiza Club splits its gaming into private rooms named for cities.
- **The eye in the sky** (BHC · Wikipedia): Early casino surveillance used catwalks hung in the ceiling above the table games, where security watched unseen. Dome cameras later took over; the domes hide which way the camera points, and they watch tables, hallways, restaurants, and elevators.
- **Signature exteriors** (AP · Wikipedia): The Mirage volcano pulled people in from the Strip. Its last scheduled eruption was July 16, 2024, and the Mirage closed July 17, 2024. The volcano was demolished, and a guitar-shaped Hard Rock tower is rising on its spot, with opening expected in the fourth quarter of 2027.

Sources: [The New Yorker on Friedman, Thomas, and Finlay](https://www.newyorker.com/magazine/2012/03/26/royal-flush-2) · [Bill Friedman](https://en.wikipedia.org/wiki/Bill_Friedman) · [UNLV hospitality pattern language](https://oasis.library.unlv.edu/cgi/viewcontent.cgi?filename=0&article=1002&context=arch_grad_capstones&type=additional) · [WATG high-limit room](https://www.watg.com/project/ballys-kansas-city-high-limit-room/) · [Business History Conference on catwalks](https://thebhc.org/catwalks-video-cameras-casinos-and-business-surveillance-1950-1980) · [Eye in the sky](https://en.wikipedia.org/wiki/Eye_in_the_sky_(camera)) · [AP on the Mirage closing](https://apnews.com/article/mirage-las-vegas-casino-hard-rock-seminole-9711659b33574ca9059649a949d7400d) · [Hard Rock Las Vegas](https://en.wikipedia.org/wiki/Hard_Rock_Las_Vegas)

### Outside Las Vegas

- [The Venetian Macao](https://en.wikipedia.org/wiki/The_Venetian_Macao) (2007): about 550,000 sq ft of casino split into four themed gaming areas, plus an indoor canal and shops. A model for one huge floor broken into themed zones, which suits Inferno's six interlocking wedges inside a single circular ring, Limbo.
- [Marina Bay Sands](https://en.wikipedia.org/wiki/Marina_Bay_Sands), Singapore (2010, Moshe Safdie): three towers joined by a 340 m SkyPark with a 150 m infinity pool on top. A model for putting the prize view at the crown. Inferno sells its upper floors as the same kind of prize, but the guests who ride up are lost souls.
- [Atlantis Paradise Island](https://en.wikipedia.org/wiki/Atlantis_Paradise_Island), Bahamas: a whole resort built on one legend, from foyer ceiling murals to named bars, with Chihuly glass in the casino. A model for carrying one story into every surface, as a Dante theme would.

### What this suggests for Inferno

- Put Wynn's playground on the bright outer walls and in Limbo, with its gift shops and attractions for visiting patrons, then let each wedge shift toward Friedman's dim, confusing maze as guests walk inward.
- Make Greed the busiest part of the public loop at the start, the way real resorts route guests through gaming. Its size can change as the six sins gain and lose souls.
- Give each wedge one landmark a listener can picture, the way real floors use ceiling height, lighting, and signage for wayfinding.
- Move the eye in the sky to the center: Vance's core holds the screens for every dome camera on the floor, and his hidden corridors reach the back of every wedge.
- Hide the centralized hotel elevators in Vance's core. In a real resort, guests cross the casino to reach the tower; at Inferno, the only way up is through an Envy room.
- Keep the volcano and the pillar of fire as the street-side spectacle that pulls guests in.

## Remaining canon questions

- What is Gluttony's Envy chamber called?

## Page sources

- crew-log: projects/music-and-media/acid-coop/lore/locations/inferno/ (README, hotel-layout-and-envy-map, exterior-and-lobby, envy, room files)
- The New Yorker, Royal Flush (2012)
- UNLV School of Architecture hospitality pattern language (2018)
- Vulture, oral history of Batman: The Animated Series and history of Feat of Clay
- CBR, interview with Paul Dini
- Harley Quinn and Poison Ivy oral history (Yahoo)
