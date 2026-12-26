# Ordinalis Motion Style Catalogue

Original design specifications for 18 distinct styles. Example copy is fictional. This is a template reference, not a client asset pack or quality certification.

| ID | Style | Visual direction | Local art needed |
| --- | --- | --- | --- |
| S01 | Golden Cut | Portrait on torn paper | Yes |
| S02 | Plait | Braids as geometric strands | Yes |
| S03 | Late Checkout | Illustrated hospitality | Yes |
| S04 | Suite Key | Room key and concierge ledger | Yes |
| S05 | Pigment | Beauty macro editorial | Yes |
| S06 | Shade Cabinet | Chromatic product index | Yes |
| S07 | Bright Idea | Surreal trades portrait | Yes |
| S08 | Filament | Electrical circuit drawing | No |
| S09 | Fitting Room | Illustrated fashion story | Yes |
| S10 | Selvedge | Tailor pattern book | No |
| S11 | Long Haul | Distribution landscape | Yes |
| S12 | Waybill | Paper route map | No |
| S13 | Keep | Yellow landscape poster | Yes |
| S14 | Sovereign | Cinematic founder poster | Yes |
| S15 | Relief | High altitude telemetry | Yes |
| S16 | Lunarium | Classical celestial editorial | Yes |
| S17 | Vanishing Point | Architectural city sketch | Yes |
| S18 | Optical Bench | Product pencil drawing | Yes |

## S01 · Golden Cut

Portrait on torn paper

Protected elements include yellow disc, monochrome braids, pulped edge. Exclude ribbon stacks, lacquer, room photo. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Profile and halo → 6-unit rough seam → dot grid → gold swipe → black display → price-note strip

- **scenes** — profile silhouette
- **transition** — ragged bottom seam
- **lowerThird** — Torn caption
- **callout** — Press strip
- **chart** — halftone columns
- **kinetic** — Ink swipe right
- **background** — yellow disc
- **icon** — dot cluster

Keep the temple left of the centre and leave enough width for hair to flow right.

The artwork opens over 12 frames. The title clock lags by 3 frames and the caption clock by 6. The exit window lasts 9 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#171614|#7A4D10|#F8BC00|#F7EFDB|#101010|15.78|
|Porcelain|#1F1E1B|#7B4E11|#F8C31F|#F9F3E5|#101010|15.07|
|Dense|#393732|#7E5114|#D8A503|#F7EFDB|#101010|10.37|
|Washed|#2D2C28|#7C4F13|#F8CA3D|#F8F1E0|#101010|12.41|
|Tinted stock|#171614|#7A4D10|#F8BC00|#F7EAC4|#101010|15.09|
|Proof|#171614|#7A4D10|#EDB401|#FBF6EC|#101010|16.79|
|Low sun|#242320|#7B4E12|#CB9B04|#F7E8BC|#101010|12.89|
|Soft grain|#34322E|#7D5014|#F8C010|#F7F0DD|#101010|11.25|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is ink swipe right.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|SpaceGrotesk 700|Inter 400|63 / 24 / 16|-1|Closest headline rhythm • default reading face|
|T2|SpaceGrotesk 700|DMSans 400|63 / 25 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|Montserrat 700|Inter 400|61 / 24 / 16|-1|Alternative headline width • default reading face|
|T4|SpaceGrotesk 700|Lato 400|63 / 24 / 16|-1|Closest headline rhythm • short descriptions|
|T5|Montserrat 700|DMSans 400|61 / 25 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|Jost 700|Inter 400|59 / 24 / 16|-1|Higher contrast in the hook • default reading face|
|T7|SpaceGrotesk 700|WorkSans 400|63 / 25 / 16|-1|Closest headline rhythm • extended captions|
|T8|Montserrat 700|Lato 400|61 / 24 / 16|-1|Alternative headline width • short descriptions|
|T9|Jost 700|DMSans 400|59 / 25 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|Manrope 700|Inter 400|63 / 24 / 16|-1|Change of stem weight • default reading face|
|T11|SpaceGrotesk 700|Manrope 400|63 / 24 / 16|-1|Closest headline rhythm • compact lines|
|T12|Montserrat 700|WorkSans 400|61 / 25 / 16|-1|Alternative headline width • extended captions|
|T13|Jost 700|Lato 400|59 / 24 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|Manrope 700|DMSans 400|63 / 25 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|Poppins 700|Inter 400|61 / 24 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|SpaceGrotesk 700|IBMPlexSans 400|63 / 25 / 16|-1|Closest headline rhythm • short labels|
|T17|Montserrat 700|Manrope 400|61 / 24 / 16|-1|Alternative headline width • compact lines|
|T18|Jost 700|WorkSans 400|59 / 25 / 16|-1|Higher contrast in the hook • extended captions|
|T19|Manrope 700|Lato 400|63 / 24 / 16|-1|Change of stem weight • short descriptions|
|T20|Poppins 700|DMSans 400|61 / 25 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|Montserrat 700|IBMPlexSans 400|61 / 25 / 16|-1|Alternative headline width • short labels|
|T22|Jost 700|Manrope 400|59 / 24 / 16|-1|Higher contrast in the hook • compact lines|
|T23|Manrope 700|WorkSans 400|63 / 25 / 16|-1|Change of stem weight • extended captions|
|T24|Poppins 700|Lato 400|61 / 24 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|Jost 700|IBMPlexSans 400|59 / 25 / 16|-1|Higher contrast in the hook • short labels|
|T26|Manrope 700|Manrope 400|63 / 24 / 16|-1|Change of stem weight • compact lines|
|T27|Poppins 700|WorkSans 400|61 / 25 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|Manrope 700|IBMPlexSans 400|63 / 25 / 16|-1|Change of stem weight • short labels|
|T29|Poppins 700|Manrope 400|61 / 24 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|Poppins 700|IBMPlexSans 400|61 / 25 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Rag plain|0|0|0|0|
|Rag keyline|1|0|0|0|
|Rag inset|2|0|0|0.04|
|Rag offset|0|4|0|0|
|Rag soft|1|0|5|0.07|
|Rag double|1|2|0|0.03|

### 5 · Layout

A cropped left-facing profile and an uneven fringe occupy the middle 43% of a tall page. Move the print to the right 53% for landscape. Keep the dot row clear of letter ascenders.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Rag master|C1|T1|1|1|1|1|
|Rag quiet|C2|T2|2|0.92|0.89|0.65|
|Rag impact|C3|T3|4|1.07|1.12|1.1|
|Rag close|C5|T5|3|1.04|0.95|1.15|
|Rag air|C4|T6|5|0.9|1|0.75|
|Rag edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

What do braids cost? | AI checks your salon’s price list.
Which length? | AI drafts a question for you to approve.


---

## S02 · Plait

Braids as geometric strands

Protected elements include magnified hair details, interlaced strands, yellow rings. Exclude paper seams, full portrait, torn captions. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Black stock → seven alternating shutters → three growing arcs → condensed capitals → yellow caption

- **scenes** — three plait bands
- **transition** — interlaced shutters
- **lowerThird** — Side knot
- **callout** — Spool
- **chart** — braid lengths
- **kinetic** — Alternating slat lift
- **background** — magnified hair details
- **icon** — double loop

Use a macro with parallel curved strands and no typography. The focal point is right of centre.

The artwork opens over 17 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 10 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFCF17|#A48E5E|#FFF6E5|#161412|#101010|12.42|
|Porcelain|#F7C817|#A38D5E|#DED6C7|#100F0D|#101010|12.07|
|Dense|#DCB316|#A08B5E|#FFF1C8|#161412|#101010|9.19|
|Washed|#E8BC16|#A28C5E|#BEB7AA|#13110F|#101010|10.44|
|Tinted stock|#FFCF17|#B29853|#FFF6E5|#2E2C28|#101010|9.42|
|Proof|#FFCF17|#A48E5E|#FFF4DB|#0C0B0A|#101010|13.29|
|Low sun|#F1C417|#B99C4A|#FFEEBC|#373430|#101010|7.46|
|Soft grain|#E1B716|#A18B5E|#EEE5D5|#151311|#101010|9.7|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is alternating slat lift.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|BebasNeue 400|WorkSans 400|80 / 23 / 16|1|Closest headline rhythm • default reading face|
|T2|BebasNeue 400|Inter 400|80 / 24 / 16|1|Closest headline rhythm • alternate reading rhythm|
|T3|BarlowCondensed 700|WorkSans 400|78 / 23 / 16|1|Alternative headline width • default reading face|
|T4|BebasNeue 400|DMMono 400|80 / 23 / 16|1|Closest headline rhythm • short descriptions|
|T5|BarlowCondensed 700|Inter 400|78 / 24 / 16|1|Alternative headline width • alternate reading rhythm|
|T6|Oswald 700|WorkSans 400|76 / 23 / 16|1|Higher contrast in the hook • default reading face|
|T7|BebasNeue 400|Lato 400|80 / 24 / 16|1|Closest headline rhythm • extended captions|
|T8|BarlowCondensed 700|DMMono 400|78 / 23 / 16|1|Alternative headline width • short descriptions|
|T9|Oswald 700|Inter 400|76 / 24 / 16|1|Higher contrast in the hook • alternate reading rhythm|
|T10|Jost 700|WorkSans 400|80 / 23 / 16|1|Change of stem weight • default reading face|
|T11|BebasNeue 400|IBMPlexSans 400|80 / 23 / 16|1|Closest headline rhythm • compact lines|
|T12|BarlowCondensed 700|Lato 400|78 / 24 / 16|1|Alternative headline width • extended captions|
|T13|Oswald 700|DMMono 400|76 / 23 / 16|1|Higher contrast in the hook • short descriptions|
|T14|Jost 700|Inter 400|80 / 24 / 16|1|Change of stem weight • alternate reading rhythm|
|T15|Montserrat 700|WorkSans 400|78 / 23 / 16|1|Secondary voice for campaigns • default reading face|
|T16|BebasNeue 400|DMSans 400|80 / 24 / 16|1|Closest headline rhythm • short labels|
|T17|BarlowCondensed 700|IBMPlexSans 400|78 / 23 / 16|1|Alternative headline width • compact lines|
|T18|Oswald 700|Lato 400|76 / 24 / 16|1|Higher contrast in the hook • extended captions|
|T19|Jost 700|DMMono 400|80 / 23 / 16|1|Change of stem weight • short descriptions|
|T20|Montserrat 700|Inter 400|78 / 24 / 16|1|Secondary voice for campaigns • alternate reading rhythm|
|T21|BarlowCondensed 700|DMSans 400|78 / 24 / 16|1|Alternative headline width • short labels|
|T22|Oswald 700|IBMPlexSans 400|76 / 23 / 16|1|Higher contrast in the hook • compact lines|
|T23|Jost 700|Lato 400|80 / 24 / 16|1|Change of stem weight • extended captions|
|T24|Montserrat 700|DMMono 400|78 / 23 / 16|1|Secondary voice for campaigns • short descriptions|
|T25|Oswald 700|DMSans 400|76 / 24 / 16|1|Higher contrast in the hook • short labels|
|T26|Jost 700|IBMPlexSans 400|80 / 23 / 16|1|Change of stem weight • compact lines|
|T27|Montserrat 700|Lato 400|78 / 24 / 16|1|Secondary voice for campaigns • extended captions|
|T28|Jost 700|DMSans 400|80 / 24 / 16|1|Change of stem weight • short labels|
|T29|Montserrat 700|IBMPlexSans 400|78 / 23 / 16|1|Secondary voice for campaigns • compact lines|
|T30|Montserrat 700|DMSans 400|78 / 24 / 16|1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Strand plain|0|0|0|0|
|Strand keyline|1|0|0|0|
|Strand inset|2|0|0|0.04|
|Strand offset|0|4|0|0|
|Strand soft|1|0|5|0.07|
|Strand double|1|2|0|0.03|

### 5 · Layout

Seven 5-unit gaps split the picture into vertical strips. Text stacks on the left in wide frames. Leave a quiet black interval above the footer.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Strand master|C1|T1|1|1|1|1|
|Strand quiet|C2|T2|2|0.92|0.89|0.65|
|Strand impact|C3|T3|4|1.07|1.12|1.1|
|Strand close|C5|T5|3|1.04|0.95|1.15|
|Strand air|C4|T6|5|0.9|1|0.75|
|Strand edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Short or long? | The message says “braids” but leaves out the length.
Ask before quoting. | AI drafts the follow-up for your stylist.


---

## S03 · Late Checkout

Illustrated hospitality

Protected elements include warm horizon, sun through glass, desk height. Exclude typographic receipt, monochrome, torn edges. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Lobby → amber light wash → paired pendants → thin rule → title rise → desk note

- **scenes** — panoramic lobby
- **transition** — glazed sweep
- **lowerThird** — Desk plinth
- **callout** — Key card
- **chart** — room windows
- **kinetic** — Sunlit curtain pull
- **background** — warm horizon
- **icon** — pendant

Position the receptionist slightly left of centre. Keep light fixtures inside the top quarter.

The artwork opens over 23 frames. The title clock lags by 2 frames and the caption clock by 4. The exit window lasts 15 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#372716|#49684C|#C56823|#FFF2D9|#101010|12.95|
|Porcelain|#3E2E1D|#4A694D|#CD7B3C|#FFF6E3|#101010|12.11|
|Dense|#554533|#4D6C4F|#B15F21|#FFF2D9|#ffffff|8.29|
|Washed|#4B3B2A|#4C6B4E|#D58F56|#FFF4DF|#101010|9.83|
|Tinted stock|#372716|#49684C|#C56823|#F9E4C6|#101010|11.57|
|Proof|#372716|#49684C|#BE6522|#FFF8EA|#101010|13.57|
|Low sun|#433322|#4B6A4D|#A95B20|#F7DFC0|#ffffff|9.38|
|Soft grain|#51412F|#4D6B4F|#C97231|#FFF3DB|#101010|8.89|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is sunlit curtain pull.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Lora 700|Lato 400|54 / 24 / 16|0|Closest headline rhythm • default reading face|
|T2|Lora 700|Nunito 400|54 / 25 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|Fraunces 700|Lato 400|52 / 24 / 16|0|Alternative headline width • default reading face|
|T4|Lora 700|Inter 400|54 / 24 / 16|0|Closest headline rhythm • short descriptions|
|T5|Fraunces 700|Nunito 400|52 / 25 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|PlayfairDisplay 700|Lato 400|50 / 24 / 16|0|Higher contrast in the hook • default reading face|
|T7|Lora 700|DMSans 400|54 / 25 / 16|0|Closest headline rhythm • extended captions|
|T8|Fraunces 700|Inter 400|52 / 24 / 16|0|Alternative headline width • short descriptions|
|T9|PlayfairDisplay 700|Nunito 400|50 / 25 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|CormorantGaramond 700|Lato 400|54 / 24 / 16|0|Change of stem weight • default reading face|
|T11|Lora 700|Carlito 400|54 / 24 / 16|0|Closest headline rhythm • compact lines|
|T12|Fraunces 700|DMSans 400|52 / 25 / 16|0|Alternative headline width • extended captions|
|T13|PlayfairDisplay 700|Inter 400|50 / 24 / 16|0|Higher contrast in the hook • short descriptions|
|T14|CormorantGaramond 700|Nunito 400|54 / 25 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|Eczar 700|Lato 400|52 / 24 / 16|0|Secondary voice for campaigns • default reading face|
|T16|Lora 700|WorkSans 400|54 / 25 / 16|0|Closest headline rhythm • short labels|
|T17|Fraunces 700|Carlito 400|52 / 24 / 16|0|Alternative headline width • compact lines|
|T18|PlayfairDisplay 700|DMSans 400|50 / 25 / 16|0|Higher contrast in the hook • extended captions|
|T19|CormorantGaramond 700|Inter 400|54 / 24 / 16|0|Change of stem weight • short descriptions|
|T20|Eczar 700|Nunito 400|52 / 25 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|Fraunces 700|WorkSans 400|52 / 25 / 16|0|Alternative headline width • short labels|
|T22|PlayfairDisplay 700|Carlito 400|50 / 24 / 16|0|Higher contrast in the hook • compact lines|
|T23|CormorantGaramond 700|DMSans 400|54 / 25 / 16|0|Change of stem weight • extended captions|
|T24|Eczar 700|Inter 400|52 / 24 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|PlayfairDisplay 700|WorkSans 400|50 / 25 / 16|0|Higher contrast in the hook • short labels|
|T26|CormorantGaramond 700|Carlito 400|54 / 24 / 16|0|Change of stem weight • compact lines|
|T27|Eczar 700|DMSans 400|52 / 25 / 16|0|Secondary voice for campaigns • extended captions|
|T28|CormorantGaramond 700|WorkSans 400|54 / 25 / 16|0|Change of stem weight • short labels|
|T29|Eczar 700|Carlito 400|52 / 24 / 16|0|Secondary voice for campaigns • compact lines|
|T30|Eczar 700|WorkSans 400|52 / 25 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Glaze plain|0|0|0|0|
|Glaze keyline|1|0|0|0|
|Glaze inset|2|0|0|0.04|
|Glaze offset|0|4|0|0|
|Glaze soft|1|0|5|0.07|
|Glaze double|1|2|0|0.03|

### 5 · Layout

Use the upper 48% for the desk and the left 58% in landscape. Keep the horizon below the pendant bases. The fine separator sits below the brand.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Glaze master|C1|T1|1|1|1|1|
|Glaze quiet|C2|T2|2|0.92|0.89|0.65|
|Glaze impact|C3|T3|4|1.07|1.12|1.1|
|Glaze close|C5|T5|3|1.04|0.95|1.15|
|Glaze air|C4|T6|5|0.9|1|0.75|
|Glaze edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Two nights. When? | A guest asks for a double room.
Ask for dates. | AI drafts the question. Reception checks the room.


---

## S04 · Suite Key

Room key and concierge ledger

Protected elements include brass key aperture, wood grain lines, room numbers. Exclude lobby panorama, arches, editorial shreds. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Wood rules → brass perimeter → radial ticks → unlocked aperture → number → plaque

- **scenes** — numbered fob
- **transition** — keyhole iris
- **lowerThird** — Concierge slip
- **callout** — Door plaque
- **chart** — key teeth
- **kinetic** — Turn key and uncover
- **background** — brass key aperture
- **icon** — brass key

Prepare a landscape view with a detail near one third of the way across. Only the key aperture is visible.

The artwork opens over 18 frames. The title clock lags by 3 frames and the caption clock by 6. The exit window lasts 13 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FCE5B4|#D1A984|#F1A947|#412516|#101010|11.33|
|Porcelain|#F5DEAE|#D0A884|#D89740|#2F1B10|#101010|12.41|
|Dense|#E0C89C|#CEA682|#F3B156|#412516|#101010|8.6|
|Washed|#E9D2A4|#CFA783|#C08439|#371F13|#101010|10.4|
|Tinted stock|#FCE5B4|#D1A984|#F1A947|#53331B|#101010|9.16|
|Proof|#FCE5B4|#D1A984|#F2AC4C|#23140C|#101010|14.45|
|Low sun|#F1D9AB|#D0A883|#F3B55D|#5A371D|#101010|7.63|
|Soft grain|#E4CC9F|#CEA682|#E49F43|#3D2315|#101010|9.27|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is turn key and uncover.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Eczar 700|Carlito 400|62 / 23 / 16|0|Closest headline rhythm • default reading face|
|T2|Eczar 700|WorkSans 400|62 / 24 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|BodoniModa 700|Carlito 400|60 / 23 / 16|0|Alternative headline width • default reading face|
|T4|Eczar 700|DMMono 400|62 / 23 / 16|0|Closest headline rhythm • short descriptions|
|T5|BodoniModa 700|WorkSans 400|60 / 24 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|Lora 700|Carlito 400|58 / 23 / 16|0|Higher contrast in the hook • default reading face|
|T7|Eczar 700|Manrope 400|62 / 24 / 16|0|Closest headline rhythm • extended captions|
|T8|BodoniModa 700|DMMono 400|60 / 23 / 16|0|Alternative headline width • short descriptions|
|T9|Lora 700|WorkSans 400|58 / 24 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|PlayfairDisplay 700|Carlito 400|62 / 23 / 16|0|Change of stem weight • default reading face|
|T11|Eczar 700|DMSans 400|62 / 23 / 16|0|Closest headline rhythm • compact lines|
|T12|BodoniModa 700|Manrope 400|60 / 24 / 16|0|Alternative headline width • extended captions|
|T13|Lora 700|DMMono 400|58 / 23 / 16|0|Higher contrast in the hook • short descriptions|
|T14|PlayfairDisplay 700|WorkSans 400|62 / 24 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|Fraunces 700|Carlito 400|60 / 23 / 16|0|Secondary voice for campaigns • default reading face|
|T16|Eczar 700|Lato 400|62 / 24 / 16|0|Closest headline rhythm • short labels|
|T17|BodoniModa 700|DMSans 400|60 / 23 / 16|0|Alternative headline width • compact lines|
|T18|Lora 700|Manrope 400|58 / 24 / 16|0|Higher contrast in the hook • extended captions|
|T19|PlayfairDisplay 700|DMMono 400|62 / 23 / 16|0|Change of stem weight • short descriptions|
|T20|Fraunces 700|WorkSans 400|60 / 24 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|BodoniModa 700|Lato 400|60 / 24 / 16|0|Alternative headline width • short labels|
|T22|Lora 700|DMSans 400|58 / 23 / 16|0|Higher contrast in the hook • compact lines|
|T23|PlayfairDisplay 700|Manrope 400|62 / 24 / 16|0|Change of stem weight • extended captions|
|T24|Fraunces 700|DMMono 400|60 / 23 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|Lora 700|Lato 400|58 / 24 / 16|0|Higher contrast in the hook • short labels|
|T26|PlayfairDisplay 700|DMSans 400|62 / 23 / 16|0|Change of stem weight • compact lines|
|T27|Fraunces 700|Manrope 400|60 / 24 / 16|0|Secondary voice for campaigns • extended captions|
|T28|PlayfairDisplay 700|Lato 400|62 / 24 / 16|0|Change of stem weight • short labels|
|T29|Fraunces 700|DMSans 400|60 / 23 / 16|0|Secondary voice for campaigns • compact lines|
|T30|Fraunces 700|Lato 400|60 / 24 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Brass plain|0|0|0|0|
|Brass keyline|1|0|0|0|
|Brass inset|2|0|0|0.04|
|Brass offset|0|4|0|0|
|Brass soft|1|0|5|0.07|
|Brass double|1|2|0|0.03|

### 5 · Layout

Anchor the keyhole at 30% height in portrait or 27% width in landscape. Use 48 fine radial marks. Retain a full ring of quiet wood around the opening.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Brass master|C1|T1|1|1|1|1|
|Brass quiet|C2|T2|2|0.92|0.89|0.65|
|Brass impact|C3|T3|4|1.07|1.12|1.1|
|Brass close|C5|T5|3|1.04|0.95|1.15|
|Brass air|C4|T6|5|0.9|1|0.75|
|Brass edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

A late arrival? | The guest asks about check-in after midnight.
Check the policy. | AI finds the hotel rule for reception to review.


---

## S05 · Pigment

Beauty macro editorial

Protected elements include single slashed lipstick, pigment streak, italic pull quote. Exclude swatch grids, glass ledgers, topographic nodes. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Parchment → diagonal macro → italic headline → nine streaks → shade note

- **scenes** — single lipstick
- **transition** — diagonal pigment mask
- **lowerThird** — Brush label
- **callout** — Pigment dab
- **chart** — pigment streaks
- **kinetic** — Pigment sweep
- **background** — single slashed lipstick
- **icon** — paint stroke

Keep the product angled from lower left to upper right with enough pigment visible.

The artwork opens over 14 frames. The title clock lags by 3 frames and the caption clock by 6. The exit window lasts 11 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#52180D|#8E3121|#CD401E|#FFF1DF|#ffffff|12.64|
|Porcelain|#582014|#8F3222|#D45939|#FFF5E8|#101010|11.94|
|Dense|#6C392C|#913525|#BC3A1C|#FFF1DF|#ffffff|8.37|
|Washed|#632E22|#903324|#DB7254|#FFF3E4|#101010|9.87|
|Tinted stock|#52180D|#8E3121|#CD401E|#FADECB|#ffffff|10.95|
|Proof|#52180D|#8E3121|#C73E1D|#FFF7EE|#ffffff|13.24|
|Low sun|#5C251A|#8F3223|#B4381B|#F8D8C4|#ffffff|9.0|
|Soft grain|#683428|#903424|#D14D2C|#FFF2E1|#ffffff|9.02|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is pigment sweep.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|PlayfairDisplay Italic 400|DMSans 400|64 / 25 / 16|-1|Closest headline rhythm • default reading face|
|T2|PlayfairDisplay Italic 400|Lato 400|64 / 26 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|BodoniModa 700|DMSans 400|62 / 25 / 16|-1|Alternative headline width • default reading face|
|T4|PlayfairDisplay Italic 400|Inter 400|64 / 25 / 16|-1|Closest headline rhythm • short descriptions|
|T5|BodoniModa 700|Lato 400|62 / 26 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|CormorantGaramond 700|DMSans 400|60 / 25 / 16|-1|Higher contrast in the hook • default reading face|
|T7|PlayfairDisplay Italic 400|Manrope 400|64 / 26 / 16|-1|Closest headline rhythm • extended captions|
|T8|BodoniModa 700|Inter 400|62 / 25 / 16|-1|Alternative headline width • short descriptions|
|T9|CormorantGaramond 700|Lato 400|60 / 26 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|PlayfairDisplay 700|DMSans 400|64 / 25 / 16|-1|Change of stem weight • default reading face|
|T11|PlayfairDisplay Italic 400|WorkSans 400|64 / 25 / 16|-1|Closest headline rhythm • compact lines|
|T12|BodoniModa 700|Manrope 400|62 / 26 / 16|-1|Alternative headline width • extended captions|
|T13|CormorantGaramond 700|Inter 400|60 / 25 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|PlayfairDisplay 700|Lato 400|64 / 26 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|Fraunces 700|DMSans 400|62 / 25 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|PlayfairDisplay Italic 400|Raleway 700|64 / 26 / 16|-1|Closest headline rhythm • short labels|
|T17|BodoniModa 700|WorkSans 400|62 / 25 / 16|-1|Alternative headline width • compact lines|
|T18|CormorantGaramond 700|Manrope 400|60 / 26 / 16|-1|Higher contrast in the hook • extended captions|
|T19|PlayfairDisplay 700|Inter 400|64 / 25 / 16|-1|Change of stem weight • short descriptions|
|T20|Fraunces 700|Lato 400|62 / 26 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|BodoniModa 700|Raleway 700|62 / 26 / 16|-1|Alternative headline width • short labels|
|T22|CormorantGaramond 700|WorkSans 400|60 / 25 / 16|-1|Higher contrast in the hook • compact lines|
|T23|PlayfairDisplay 700|Manrope 400|64 / 26 / 16|-1|Change of stem weight • extended captions|
|T24|Fraunces 700|Inter 400|62 / 25 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|CormorantGaramond 700|Raleway 700|60 / 26 / 16|-1|Higher contrast in the hook • short labels|
|T26|PlayfairDisplay 700|WorkSans 400|64 / 25 / 16|-1|Change of stem weight • compact lines|
|T27|Fraunces 700|Manrope 400|62 / 26 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|PlayfairDisplay 700|Raleway 700|64 / 26 / 16|-1|Change of stem weight • short labels|
|T29|Fraunces 700|WorkSans 400|62 / 25 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|Fraunces 700|Raleway 700|62 / 26 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Rouge plain|0|0|0|0|
|Rouge keyline|1|0|0|0|
|Rouge inset|2|0|0|0.04|
|Rouge offset|0|4|0|0|
|Rouge soft|1|0|5|0.07|
|Rouge double|1|2|0|0.03|

### 5 · Layout

A diagonal cut takes the middle 49% of tall layouts. In landscape the image occupies 48% on the left. Keep the italic descenders above the pigment stroke.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Rouge master|C1|T1|1|1|1|1|
|Rouge quiet|C2|T2|2|0.92|0.89|0.65|
|Rouge impact|C3|T3|4|1.07|1.12|1.1|
|Rouge close|C5|T5|3|1.04|0.95|1.15|
|Rouge air|C4|T6|5|0.9|1|0.75|
|Rouge edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Which finish? | A shopper asks for rose lipstick.
Satin or matte? | AI checks the catalogue and drafts both options.


---

## S06 · Shade Cabinet

Chromatic product index

Protected elements include isolated colour wells, vertical index, magnification. Exclude free brush strokes, full photograph, maps. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Dark plum stock → four cropped wells → rim arcs → number → rounded index

- **scenes** — macro samples
- **transition** — circle sequence
- **lowerThird** — Index row
- **callout** — Pan number
- **chart** — well diameters
- **kinetic** — Wells fill in order
- **background** — isolated colour wells
- **icon** — sample disc

Use close detail at several locations. The four crops sample different positions of the same image.

The artwork opens over 16 frames. The title clock lags by 5 frames and the caption clock by 10. The exit window lasts 8 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFEBDE|#CF9280|#FF9C73|#48160E|#101010|13.02|
|Porcelain|#F9E4D7|#CF917F|#E58965|#35100A|#101010|13.91|
|Dense|#E4CBBF|#CC8E7C|#FFA782|#48160E|#101010|9.73|
|Washed|#EDD6C9|#CD907D|#CC7657|#3D130C|#101010|11.61|
|Tinted stock|#FFEBDE|#CF9280|#FF9C73|#5B2419|#101010|10.63|
|Proof|#FFEBDE|#CF9280|#FFA078|#270C08|#101010|15.92|
|Low sun|#F4DED2|#D49D8B|#FFAC88|#62291C|#101010|8.76|
|Soft grain|#E7CFC3|#CD8F7D|#F1926B|#44150D|#101010|10.38|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is wells fill in order.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Poppins 700|DMMono 400|53 / 23 / 16|0|Closest headline rhythm • default reading face|
|T2|Poppins 700|IBMPlexSans 400|53 / 24 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|Jost 700|DMMono 400|51 / 23 / 16|0|Alternative headline width • default reading face|
|T4|Poppins 700|WorkSans 400|53 / 23 / 16|0|Closest headline rhythm • short descriptions|
|T5|Jost 700|IBMPlexSans 400|51 / 24 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|Raleway 700|DMMono 400|49 / 23 / 16|0|Higher contrast in the hook • default reading face|
|T7|Poppins 700|DMSans 400|53 / 24 / 16|0|Closest headline rhythm • extended captions|
|T8|Jost 700|WorkSans 400|51 / 23 / 16|0|Alternative headline width • short descriptions|
|T9|Raleway 700|IBMPlexSans 400|49 / 24 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|Manrope 700|DMMono 400|53 / 23 / 16|0|Change of stem weight • default reading face|
|T11|Poppins 700|Inter 400|53 / 23 / 16|0|Closest headline rhythm • compact lines|
|T12|Jost 700|DMSans 400|51 / 24 / 16|0|Alternative headline width • extended captions|
|T13|Raleway 700|WorkSans 400|49 / 23 / 16|0|Higher contrast in the hook • short descriptions|
|T14|Manrope 700|IBMPlexSans 400|53 / 24 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|SpaceGrotesk 700|DMMono 400|51 / 23 / 16|0|Secondary voice for campaigns • default reading face|
|T16|Poppins 700|Lato 400|53 / 24 / 16|0|Closest headline rhythm • short labels|
|T17|Jost 700|Inter 400|51 / 23 / 16|0|Alternative headline width • compact lines|
|T18|Raleway 700|DMSans 400|49 / 24 / 16|0|Higher contrast in the hook • extended captions|
|T19|Manrope 700|WorkSans 400|53 / 23 / 16|0|Change of stem weight • short descriptions|
|T20|SpaceGrotesk 700|IBMPlexSans 400|51 / 24 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|Jost 700|Lato 400|51 / 24 / 16|0|Alternative headline width • short labels|
|T22|Raleway 700|Inter 400|49 / 23 / 16|0|Higher contrast in the hook • compact lines|
|T23|Manrope 700|DMSans 400|53 / 24 / 16|0|Change of stem weight • extended captions|
|T24|SpaceGrotesk 700|WorkSans 400|51 / 23 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|Raleway 700|Lato 400|49 / 24 / 16|0|Higher contrast in the hook • short labels|
|T26|Manrope 700|Inter 400|53 / 23 / 16|0|Change of stem weight • compact lines|
|T27|SpaceGrotesk 700|DMSans 400|51 / 24 / 16|0|Secondary voice for campaigns • extended captions|
|T28|Manrope 700|Lato 400|53 / 24 / 16|0|Change of stem weight • short labels|
|T29|SpaceGrotesk 700|Inter 400|51 / 23 / 16|0|Secondary voice for campaigns • compact lines|
|T30|SpaceGrotesk 700|Lato 400|51 / 24 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Pan plain|0|0|0|0|
|Pan keyline|1|0|0|0|
|Pan inset|2|0|0|0.04|
|Pan offset|0|4|0|0|
|Pan soft|1|0|5|0.07|
|Pan double|1|2|0|0.03|

### 5 · Layout

Four wells sit on a two by two grid. Keep the title and index above the wells, or place both in the left column when wide. Reserve one well diameter between lines of copy.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Pan master|C1|T1|1|1|1|1|
|Pan quiet|C2|T2|2|0.92|0.89|0.65|
|Pan impact|C3|T3|4|1.07|1.12|1.1|
|Pan close|C5|T5|3|1.04|0.95|1.15|
|Pan air|C4|T6|5|0.9|1|0.75|
|Pan edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Rose in stock? | AI finds the shade in your catalogue.
Check the shelf. | Your team confirms availability before replying.


---

## S07 · Bright Idea

Surreal trades portrait

Protected elements include bulb head, orange halo, vintage photographic texture. Exclude wire-only plans, beauty cards, key fobs. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Pulp stock → stepped exposure → 19 flash lines → heavy uppercase → factory label

- **scenes** — standing figure
- **transition** — exposure cut
- **lowerThird** — Factory stamp
- **callout** — Idea flag
- **chart** — spark angles
- **kinetic** — Flash then print
- **background** — bulb head
- **icon** — spark

Use a symbolic object replacing the head, without a real person’s identifying features.

The artwork opens over 10 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 8 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#201D16|#7A3816|#ED7625|#EFDFBC|#101010|12.77|
|Porcelain|#27241C|#7B3917|#ED853A|#F3E8CE|#101010|12.72|
|Dense|#3F3A2F|#7D3C19|#D06A23|#EFDFBC|#101010|8.59|
|Washed|#353027|#7C3B18|#EE934F|#F1E4C6|#101010|10.39|
|Tinted stock|#201D16|#7A3816|#ED7625|#EFD4AC|#101010|11.76|
|Proof|#201D16|#7A3816|#E37224|#F6EEDB|#101010|14.55|
|Low sun|#2C2920|#7B3A17|#C46422|#EFD0A7|#101010|9.86|
|Soft grain|#3B362C|#7D3B19|#ED7E30|#F0E1C0|#101010|9.28|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is flash then print.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|BarlowCondensed 700|IBMPlexSans 400|72 / 24 / 16|0|Closest headline rhythm • default reading face|
|T2|BarlowCondensed 700|DMMono 400|72 / 25 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|Oswald 700|IBMPlexSans 400|70 / 24 / 16|0|Alternative headline width • default reading face|
|T4|BarlowCondensed 700|Lato 400|72 / 24 / 16|0|Closest headline rhythm • short descriptions|
|T5|Oswald 700|DMMono 400|70 / 25 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|BebasNeue 400|IBMPlexSans 400|68 / 24 / 16|0|Higher contrast in the hook • default reading face|
|T7|BarlowCondensed 700|Carlito 400|72 / 25 / 16|0|Closest headline rhythm • extended captions|
|T8|Oswald 700|Lato 400|70 / 24 / 16|0|Alternative headline width • short descriptions|
|T9|BebasNeue 400|DMMono 400|68 / 25 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|Eczar 700|IBMPlexSans 400|72 / 24 / 16|0|Change of stem weight • default reading face|
|T11|BarlowCondensed 700|WorkSans 400|72 / 24 / 16|0|Closest headline rhythm • compact lines|
|T12|Oswald 700|Carlito 400|70 / 25 / 16|0|Alternative headline width • extended captions|
|T13|BebasNeue 400|Lato 400|68 / 24 / 16|0|Higher contrast in the hook • short descriptions|
|T14|Eczar 700|DMMono 400|72 / 25 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|IBMPlexSans 700|IBMPlexSans 400|70 / 24 / 16|0|Secondary voice for campaigns • default reading face|
|T16|BarlowCondensed 700|Inter 400|72 / 25 / 16|0|Closest headline rhythm • short labels|
|T17|Oswald 700|WorkSans 400|70 / 24 / 16|0|Alternative headline width • compact lines|
|T18|BebasNeue 400|Carlito 400|68 / 25 / 16|0|Higher contrast in the hook • extended captions|
|T19|Eczar 700|Lato 400|72 / 24 / 16|0|Change of stem weight • short descriptions|
|T20|IBMPlexSans 700|DMMono 400|70 / 25 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|Oswald 700|Inter 400|70 / 25 / 16|0|Alternative headline width • short labels|
|T22|BebasNeue 400|WorkSans 400|68 / 24 / 16|0|Higher contrast in the hook • compact lines|
|T23|Eczar 700|Carlito 400|72 / 25 / 16|0|Change of stem weight • extended captions|
|T24|IBMPlexSans 700|Lato 400|70 / 24 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|BebasNeue 400|Inter 400|68 / 25 / 16|0|Higher contrast in the hook • short labels|
|T26|Eczar 700|WorkSans 400|72 / 24 / 16|0|Change of stem weight • compact lines|
|T27|IBMPlexSans 700|Carlito 400|70 / 25 / 16|0|Secondary voice for campaigns • extended captions|
|T28|Eczar 700|Inter 400|72 / 25 / 16|0|Change of stem weight • short labels|
|T29|IBMPlexSans 700|WorkSans 400|70 / 24 / 16|0|Secondary voice for campaigns • compact lines|
|T30|IBMPlexSans 700|Inter 400|70 / 25 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Print plain|0|0|0|0|
|Print keyline|1|0|0|0|
|Print inset|2|0|0|0.04|
|Print offset|0|4|0|0|
|Print soft|1|0|5|0.07|
|Print double|1|2|0|0.03|

### 5 · Layout

The head is anchored at 43% of the photo width. Leave the shoulders below its orange ring. Split at 47% in wide layouts and keep the caption on the title side.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Print master|C1|T1|1|1|1|1|
|Print quiet|C2|T2|2|0.92|0.89|0.65|
|Print impact|C3|T3|4|1.07|1.12|1.1|
|Print close|C5|T5|3|1.04|0.95|1.15|
|Print air|C4|T6|5|0.9|1|0.75|
|Print edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

12 bags. Which grade? | A cement order is missing a key detail.
Ask for the grade. | AI prepares a follow-up before you quote.


---

## S08 · Filament

Electrical circuit drawing

Protected elements include orange traces, coiled filament, schematic nodes. Exclude human portraits, grain fields, photo panels. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Point grid → glass outline → screw base → horizontal trace → glowing wire → bench note

- **scenes** — drawn glass envelope
- **transition** — line retract
- **lowerThird** — Bench legend
- **callout** — Contact label
- **chart** — lit terminals
- **kinetic** — Circuit draw on
- **background** — orange traces
- **icon** — wire terminal

Procedural illustration. Change the wire path in the local scene source only.

The artwork opens over 25 frames. The title clock lags by 5 frames and the caption clock by 10. The exit window lasts 12 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFEED5|#C8A475|#FF9C37|#201B14|#101010|15.01|
|Porcelain|#F7E7CE|#C7A374|#E08A32|#17140F|#101010|15.11|
|Dense|#DECEB8|#C4A072|#FFA74D|#201B14|#101010|11.09|
|Washed|#E9D9C2|#C6A273|#C1782D|#1B1711|#101010|12.88|
|Tinted stock|#FFEED5|#C8A475|#FF9C37|#372918|#101010|12.35|
|Proof|#FFEED5|#C8A475|#FFA03F|#110F0B|#101010|16.81|
|Low sun|#F2E1C9|#C7A374|#FFAC57|#3F2D19|#101010|10.24|
|Soft grain|#E2D3BC|#C5A172|#EE9234|#1E1913|#101010|11.86|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is circuit draw on.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|IBMPlexSans 700|DMMono 400|51 / 23 / 16|0|Closest headline rhythm • default reading face|
|T2|IBMPlexSans 700|Inter 400|51 / 24 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|SpaceGrotesk 700|DMMono 400|49 / 23 / 16|0|Alternative headline width • default reading face|
|T4|IBMPlexSans 700|IBMPlexSans 400|51 / 23 / 16|0|Closest headline rhythm • short descriptions|
|T5|SpaceGrotesk 700|Inter 400|49 / 24 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|Oswald 700|DMMono 400|47 / 23 / 16|0|Higher contrast in the hook • default reading face|
|T7|IBMPlexSans 700|WorkSans 400|51 / 24 / 16|0|Closest headline rhythm • extended captions|
|T8|SpaceGrotesk 700|IBMPlexSans 400|49 / 23 / 16|0|Alternative headline width • short descriptions|
|T9|Oswald 700|Inter 400|47 / 24 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|WorkSans 700|DMMono 400|51 / 23 / 16|0|Change of stem weight • default reading face|
|T11|IBMPlexSans 700|Lato 400|51 / 23 / 16|0|Closest headline rhythm • compact lines|
|T12|SpaceGrotesk 700|WorkSans 400|49 / 24 / 16|0|Alternative headline width • extended captions|
|T13|Oswald 700|IBMPlexSans 400|47 / 23 / 16|0|Higher contrast in the hook • short descriptions|
|T14|WorkSans 700|Inter 400|51 / 24 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|BarlowCondensed 700|DMMono 400|49 / 23 / 16|0|Secondary voice for campaigns • default reading face|
|T16|IBMPlexSans 700|Manrope 400|51 / 24 / 16|0|Closest headline rhythm • short labels|
|T17|SpaceGrotesk 700|Lato 400|49 / 23 / 16|0|Alternative headline width • compact lines|
|T18|Oswald 700|WorkSans 400|47 / 24 / 16|0|Higher contrast in the hook • extended captions|
|T19|WorkSans 700|IBMPlexSans 400|51 / 23 / 16|0|Change of stem weight • short descriptions|
|T20|BarlowCondensed 700|Inter 400|49 / 24 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|SpaceGrotesk 700|Manrope 400|49 / 24 / 16|0|Alternative headline width • short labels|
|T22|Oswald 700|Lato 400|47 / 23 / 16|0|Higher contrast in the hook • compact lines|
|T23|WorkSans 700|WorkSans 400|51 / 24 / 16|0|Change of stem weight • extended captions|
|T24|BarlowCondensed 700|IBMPlexSans 400|49 / 23 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|Oswald 700|Manrope 400|47 / 24 / 16|0|Higher contrast in the hook • short labels|
|T26|WorkSans 700|Lato 400|51 / 23 / 16|0|Change of stem weight • compact lines|
|T27|BarlowCondensed 700|WorkSans 400|49 / 24 / 16|0|Secondary voice for campaigns • extended captions|
|T28|WorkSans 700|Manrope 400|51 / 24 / 16|0|Change of stem weight • short labels|
|T29|BarlowCondensed 700|Lato 400|49 / 23 / 16|0|Secondary voice for campaigns • compact lines|
|T30|BarlowCondensed 700|Manrope 400|49 / 24 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Copper plain|0|0|0|0|
|Copper keyline|1|0|0|0|
|Copper inset|2|0|0|0.04|
|Copper offset|0|4|0|0|
|Copper soft|1|0|5|0.07|
|Copper double|1|2|0|0.03|

### 5 · Layout

Leave one bulb radius above and below the centre of the glass. Shift the illustration to the left 56% on wide screens. Connect only the two visible terminals.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Copper master|C1|T1|1|1|1|1|
|Copper quiet|C2|T2|2|0.92|0.89|0.65|
|Copper impact|C3|T3|4|1.07|1.12|1.1|
|Copper close|C5|T5|3|1.04|0.95|1.15|
|Copper air|C4|T6|5|0.9|1|0.75|
|Copper edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Which fitting? | A buyer asks for bulbs without a fitting type.
Screw or bayonet? | AI drafts a question for the counter team.


---

## S09 · Fitting Room

Illustrated fashion story

Protected elements include arched boutique, forest dress, peach backdrop. Exclude price tags, machine callouts, grunge. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Peach field → draped vertical reveal → arch outline → serif display → atelier note

- **scenes** — full figure
- **transition** — arch closes
- **lowerThird** — Atelier note
- **callout** — Fabric chip
- **chart** — hanging lengths
- **kinetic** — Draped reveal
- **background** — arched boutique
- **icon** — arch crest

Centre the hanger and subject. Allow room for the rounded opening.

The artwork opens over 26 frames. The title clock lags by 2 frames and the caption clock by 4. The exit window lasts 16 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#113F35|#854A3A|#396F58|#FBE0CD|#ffffff|9.32|
|Porcelain|#19453A|#864A3B|#547F68|#FCE8DA|#ffffff|9.06|
|Dense|#34574C|#894C3D|#336853|#FBE0CD|#ffffff|6.37|
|Washed|#284F44|#884B3C|#6F8F79|#FCE5D4|#101010|7.55|
|Tinted stock|#113F35|#854A3A|#396F58|#E7D4C1|#ffffff|8.17|
|Proof|#113F35|#854A3A|#376D56|#FDEEE4|#ffffff|10.37|
|Low sun|#1F493E|#774B3B|#316551|#E0D0BD|#ffffff|6.69|
|Soft grain|#2F5449|#894C3D|#487761|#FBE2D0|#ffffff|6.8|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is draped reveal.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|CormorantGaramond 700|Manrope 400|67 / 24 / 16|-1|Closest headline rhythm • default reading face|
|T2|CormorantGaramond 700|Nunito 400|67 / 25 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|PlayfairDisplay Italic 400|Manrope 400|65 / 24 / 16|-1|Alternative headline width • default reading face|
|T4|CormorantGaramond 700|Lato 400|67 / 24 / 16|-1|Closest headline rhythm • short descriptions|
|T5|PlayfairDisplay Italic 400|Nunito 400|65 / 25 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|BodoniModa 700|Manrope 400|63 / 24 / 16|-1|Higher contrast in the hook • default reading face|
|T7|CormorantGaramond 700|DMSans 400|67 / 25 / 16|-1|Closest headline rhythm • extended captions|
|T8|PlayfairDisplay Italic 400|Lato 400|65 / 24 / 16|-1|Alternative headline width • short descriptions|
|T9|BodoniModa 700|Nunito 400|63 / 25 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|Fraunces 700|Manrope 400|67 / 24 / 16|-1|Change of stem weight • default reading face|
|T11|CormorantGaramond 700|Inter 400|67 / 24 / 16|-1|Closest headline rhythm • compact lines|
|T12|PlayfairDisplay Italic 400|DMSans 400|65 / 25 / 16|-1|Alternative headline width • extended captions|
|T13|BodoniModa 700|Lato 400|63 / 24 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|Fraunces 700|Nunito 400|67 / 25 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|Lora 700|Manrope 400|65 / 24 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|CormorantGaramond 700|WorkSans 400|67 / 25 / 16|-1|Closest headline rhythm • short labels|
|T17|PlayfairDisplay Italic 400|Inter 400|65 / 24 / 16|-1|Alternative headline width • compact lines|
|T18|BodoniModa 700|DMSans 400|63 / 25 / 16|-1|Higher contrast in the hook • extended captions|
|T19|Fraunces 700|Lato 400|67 / 24 / 16|-1|Change of stem weight • short descriptions|
|T20|Lora 700|Nunito 400|65 / 25 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|PlayfairDisplay Italic 400|WorkSans 400|65 / 25 / 16|-1|Alternative headline width • short labels|
|T22|BodoniModa 700|Inter 400|63 / 24 / 16|-1|Higher contrast in the hook • compact lines|
|T23|Fraunces 700|DMSans 400|67 / 25 / 16|-1|Change of stem weight • extended captions|
|T24|Lora 700|Lato 400|65 / 24 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|BodoniModa 700|WorkSans 400|63 / 25 / 16|-1|Higher contrast in the hook • short labels|
|T26|Fraunces 700|Inter 400|67 / 24 / 16|-1|Change of stem weight • compact lines|
|T27|Lora 700|DMSans 400|65 / 25 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|Fraunces 700|WorkSans 400|67 / 25 / 16|-1|Change of stem weight • short labels|
|T29|Lora 700|Inter 400|65 / 24 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|Lora 700|WorkSans 400|65 / 25 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Drape plain|0|0|0|0|
|Drape keyline|1|0|0|0|
|Drape inset|2|0|0|0.04|
|Drape offset|0|4|0|0|
|Drape soft|1|0|5|0.07|
|Drape double|1|2|0|0.03|

### 5 · Layout

A 78.6% wide arch frames the figure in portrait. In landscape reserve 41.5% for the right window. Keep a seven-unit border gap around the arch.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Drape master|C1|T1|1|1|1|1|
|Drape quiet|C2|T2|2|0.92|0.89|0.65|
|Drape impact|C3|T3|4|1.07|1.12|1.1|
|Drape close|C5|T5|3|1.04|0.95|1.15|
|Drape air|C4|T6|5|0.9|1|0.75|
|Drape edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Will it fit? | A shopper wants the waist measurement.
Read the size guide. | AI finds the dress measurements for review.


---

## S10 · Selvedge

Tailor pattern book

Protected elements include stitched edges, fabric swatches, measurement ticks. Exclude figurative scenes, torn paper, portrait arch. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Fold gradients → thread hatching → ruler → running stitch → buttons → woven note

- **scenes** — fabric folds
- **transition** — seam unzip
- **lowerThird** — Woven tab
- **callout** — Size marker
- **chart** — tape lengths
- **kinetic** — Stitch from hem
- **background** — stitched edges
- **icon** — thread spool

Procedural fabric only. Tune stitch density and fold paths locally.

The artwork opens over 19 frames. The title clock lags by 3 frames and the caption clock by 6. The exit window lasts 12 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFEAD5|#BEDCCB|#F9B386|#073E35|#101010|10.28|
|Porcelain|#F6E4CF|#BDDBCB|#D7A37B|#052D27|#101010|11.99|
|Dense|#DAD0BD|#B9D9C8|#FABB91|#073E35|#101010|7.85|
|Washed|#E6D9C5|#BBDAC9|#B5926F|#06352D|#101010|9.71|
|Tinted stock|#FFEAD5|#BEDCCB|#F9B386|#204A3E|#101010|8.52|
|Proof|#FFEAD5|#BEDCCB|#F9B68A|#04211D|#101010|14.5|
|Low sun|#F0E0CB|#BCDBCA|#FABE96|#294E40|#101010|7.19|
|Soft grain|#DFD4C0|#BAD9C9|#E7AA80|#073A32|#101010|8.62|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is stitch from hem.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Jost 700|WorkSans 400|58 / 23 / 16|1|Closest headline rhythm • default reading face|
|T2|Jost 700|Lato 400|58 / 24 / 16|1|Closest headline rhythm • alternate reading rhythm|
|T3|WorkSans 700|WorkSans 400|56 / 23 / 16|1|Alternative headline width • default reading face|
|T4|Jost 700|DMMono 400|58 / 23 / 16|1|Closest headline rhythm • short descriptions|
|T5|WorkSans 700|Lato 400|56 / 24 / 16|1|Alternative headline width • alternate reading rhythm|
|T6|Montserrat 700|WorkSans 400|54 / 23 / 16|1|Higher contrast in the hook • default reading face|
|T7|Jost 700|Manrope 400|58 / 24 / 16|1|Closest headline rhythm • extended captions|
|T8|WorkSans 700|DMMono 400|56 / 23 / 16|1|Alternative headline width • short descriptions|
|T9|Montserrat 700|Lato 400|54 / 24 / 16|1|Higher contrast in the hook • alternate reading rhythm|
|T10|Raleway 700|WorkSans 400|58 / 23 / 16|1|Change of stem weight • default reading face|
|T11|Jost 700|Nunito 400|58 / 23 / 16|1|Closest headline rhythm • compact lines|
|T12|WorkSans 700|Manrope 400|56 / 24 / 16|1|Alternative headline width • extended captions|
|T13|Montserrat 700|DMMono 400|54 / 23 / 16|1|Higher contrast in the hook • short descriptions|
|T14|Raleway 700|Lato 400|58 / 24 / 16|1|Change of stem weight • alternate reading rhythm|
|T15|Poppins 700|WorkSans 400|56 / 23 / 16|1|Secondary voice for campaigns • default reading face|
|T16|Jost 700|IBMPlexSans 400|58 / 24 / 16|1|Closest headline rhythm • short labels|
|T17|WorkSans 700|Nunito 400|56 / 23 / 16|1|Alternative headline width • compact lines|
|T18|Montserrat 700|Manrope 400|54 / 24 / 16|1|Higher contrast in the hook • extended captions|
|T19|Raleway 700|DMMono 400|58 / 23 / 16|1|Change of stem weight • short descriptions|
|T20|Poppins 700|Lato 400|56 / 24 / 16|1|Secondary voice for campaigns • alternate reading rhythm|
|T21|WorkSans 700|IBMPlexSans 400|56 / 24 / 16|1|Alternative headline width • short labels|
|T22|Montserrat 700|Nunito 400|54 / 23 / 16|1|Higher contrast in the hook • compact lines|
|T23|Raleway 700|Manrope 400|58 / 24 / 16|1|Change of stem weight • extended captions|
|T24|Poppins 700|DMMono 400|56 / 23 / 16|1|Secondary voice for campaigns • short descriptions|
|T25|Montserrat 700|IBMPlexSans 400|54 / 24 / 16|1|Higher contrast in the hook • short labels|
|T26|Raleway 700|Nunito 400|58 / 23 / 16|1|Change of stem weight • compact lines|
|T27|Poppins 700|Manrope 400|56 / 24 / 16|1|Secondary voice for campaigns • extended captions|
|T28|Raleway 700|IBMPlexSans 400|58 / 24 / 16|1|Change of stem weight • short labels|
|T29|Poppins 700|Nunito 400|56 / 23 / 16|1|Secondary voice for campaigns • compact lines|
|T30|Poppins 700|IBMPlexSans 400|56 / 24 / 16|1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Hem plain|0|0|0|0|
|Hem keyline|1|0|0|0|
|Hem inset|2|0|0|0.04|
|Hem offset|0|4|0|0|
|Hem soft|1|0|5|0.07|
|Hem double|1|2|0|0.03|

### 5 · Layout

A 36% wide cloth strip expands to 48% in landscape. Keep a 36-unit gutter between the tape and text. Give the title room to wrap to four lines.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Hem master|C1|T1|1|1|1|1|
|Hem quiet|C2|T2|2|0.92|0.89|0.65|
|Hem impact|C3|T3|4|1.07|1.12|1.1|
|Hem close|C5|T5|3|1.04|0.95|1.15|
|Hem air|C4|T6|5|0.9|1|0.75|
|Hem edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

One size label. | Two dresses may have different cuts.
Check the garment. | AI pulls the measurements from each listing.


---

## S11 · Long Haul

Distribution landscape

Protected elements include lateral road, horizon, warm disc. Exclude map pins, dashboards, serif posters. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Roadside plate → moving divider → tyre marks → narrow caps → road sign

- **scenes** — truck in landscape
- **transition** — horizontal shutter
- **lowerThird** — Road sign
- **callout** — Roadside marker
- **chart** — road dashes
- **kinetic** — Truck window opens
- **background** — lateral road
- **icon** — double tyre

Crop toward the vehicle cab and leave a continuous horizon.

The artwork opens over 15 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 9 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#282419|#764C1B|#F1AE03|#FFF0CA|#101010|13.69|
|Porcelain|#302B1F|#774D1B|#F3B71F|#FFF4D8|#101010|12.87|
|Dense|#484334|#7A501E|#D59B06|#FFF0CA|#101010|8.73|
|Washed|#3E382B|#794F1D|#F5C03B|#FFF2D2|#101010|10.46|
|Tinted stock|#282419|#764C1B|#F1AE03|#FEE9B5|#101010|12.93|
|Proof|#282419|#764C1B|#E7A704|#FFF7E2|#101010|14.49|
|Low sun|#353024|#784E1C|#C99207|#FDE7AE|#101010|10.76|
|Soft grain|#443F30|#7A501E|#F2B312|#FFF1CD|#101010|9.36|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is truck window opens.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Oswald 700|Carlito 400|73 / 23 / 16|1|Closest headline rhythm • default reading face|
|T2|Oswald 700|Lato 400|73 / 24 / 16|1|Closest headline rhythm • alternate reading rhythm|
|T3|BebasNeue 400|Carlito 400|71 / 23 / 16|1|Alternative headline width • default reading face|
|T4|Oswald 700|DMSans 400|73 / 23 / 16|1|Closest headline rhythm • short descriptions|
|T5|BebasNeue 400|Lato 400|71 / 24 / 16|1|Alternative headline width • alternate reading rhythm|
|T6|BarlowCondensed 700|Carlito 400|69 / 23 / 16|1|Higher contrast in the hook • default reading face|
|T7|Oswald 700|WorkSans 400|73 / 24 / 16|1|Closest headline rhythm • extended captions|
|T8|BebasNeue 400|DMSans 400|71 / 23 / 16|1|Alternative headline width • short descriptions|
|T9|BarlowCondensed 700|Lato 400|69 / 24 / 16|1|Higher contrast in the hook • alternate reading rhythm|
|T10|Montserrat 700|Carlito 400|73 / 23 / 16|1|Change of stem weight • default reading face|
|T11|Oswald 700|Inter 400|73 / 23 / 16|1|Closest headline rhythm • compact lines|
|T12|BebasNeue 400|WorkSans 400|71 / 24 / 16|1|Alternative headline width • extended captions|
|T13|BarlowCondensed 700|DMSans 400|69 / 23 / 16|1|Higher contrast in the hook • short descriptions|
|T14|Montserrat 700|Lato 400|73 / 24 / 16|1|Change of stem weight • alternate reading rhythm|
|T15|SpaceGrotesk 700|Carlito 400|71 / 23 / 16|1|Secondary voice for campaigns • default reading face|
|T16|Oswald 700|DMMono 400|73 / 24 / 16|1|Closest headline rhythm • short labels|
|T17|BebasNeue 400|Inter 400|71 / 23 / 16|1|Alternative headline width • compact lines|
|T18|BarlowCondensed 700|WorkSans 400|69 / 24 / 16|1|Higher contrast in the hook • extended captions|
|T19|Montserrat 700|DMSans 400|73 / 23 / 16|1|Change of stem weight • short descriptions|
|T20|SpaceGrotesk 700|Lato 400|71 / 24 / 16|1|Secondary voice for campaigns • alternate reading rhythm|
|T21|BebasNeue 400|DMMono 400|71 / 24 / 16|1|Alternative headline width • short labels|
|T22|BarlowCondensed 700|Inter 400|69 / 23 / 16|1|Higher contrast in the hook • compact lines|
|T23|Montserrat 700|WorkSans 400|73 / 24 / 16|1|Change of stem weight • extended captions|
|T24|SpaceGrotesk 700|DMSans 400|71 / 23 / 16|1|Secondary voice for campaigns • short descriptions|
|T25|BarlowCondensed 700|DMMono 400|69 / 24 / 16|1|Higher contrast in the hook • short labels|
|T26|Montserrat 700|Inter 400|73 / 23 / 16|1|Change of stem weight • compact lines|
|T27|SpaceGrotesk 700|WorkSans 400|71 / 24 / 16|1|Secondary voice for campaigns • extended captions|
|T28|Montserrat 700|DMMono 400|73 / 24 / 16|1|Change of stem weight • short labels|
|T29|SpaceGrotesk 700|Inter 400|71 / 23 / 16|1|Secondary voice for campaigns • compact lines|
|T30|SpaceGrotesk 700|DMMono 400|71 / 24 / 16|1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Tarmac plain|0|0|0|0|
|Tarmac keyline|1|0|0|0|
|Tarmac inset|2|0|0|0.04|
|Tarmac offset|0|4|0|0|
|Tarmac soft|1|0|5|0.07|
|Tarmac double|1|2|0|0.03|

### 5 · Layout

Place the vehicle on the lower edge of a 51% tall window. On wide frames keep 62% for the landscape. The dashed baseline anchors the two moving wheel marks.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Tarmac master|C1|T1|1|1|1|1|
|Tarmac quiet|C2|T2|2|0.92|0.89|0.65|
|Tarmac impact|C3|T3|4|1.07|1.12|1.1|
|Tarmac close|C5|T5|3|1.04|0.95|1.15|
|Tarmac air|C4|T6|5|0.9|1|0.75|
|Tarmac edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

40 cases. Where to? | The delivery town is missing.
Ask before loading. | AI flags the gap for your sales team.


---

## S12 · Waybill

Paper route map

Protected elements include contour lines, dotted trail, route waypoints. Exclude truck photograph, mountain HUD, cosmetic textures. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Kraft stock → rotated contour ellipses → compass marks → five dashed links → six stops → manifest

- **scenes** — flat terrain
- **transition** — dotted wipe
- **lowerThird** — Manifest tab
- **callout** — Depot marker
- **chart** — stop counts
- **kinetic** — Route draws to destination
- **background** — contour lines
- **icon** — pin

Procedural diagram. Its path is illustrative and carries no geographic assertion.

The artwork opens over 22 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 14 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#3C3122|#5F4C34|#AF4A12|#EADCB9|#ffffff|9.33|
|Porcelain|#423727|#604D34|#B75E29|#F0E5CC|#ffffff|9.29|
|Dense|#564B39|#624F36|#9F4614|#EADCB9|#ffffff|6.27|
|Washed|#4D4231|#614E35|#C07341|#EDE1C4|#101010|7.56|
|Tinted stock|#3C3122|#5F4C34|#AF4A12|#E4CDA7|#ffffff|8.21|
|Proof|#3C3122|#5F4C34|#A94913|#F4ECD9|#ffffff|10.79|
|Low sun|#463B2B|#604D35|#984515|#E2C8A2|#ffffff|6.78|
|Soft grain|#534736|#624F36|#B3551F|#EBDEBD|#ffffff|6.77|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is route draws to destination.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|WorkSans 700|DMMono 400|52 / 24 / 16|0|Closest headline rhythm • default reading face|
|T2|WorkSans 700|Carlito 400|52 / 25 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|IBMPlexSans 700|DMMono 400|50 / 24 / 16|0|Alternative headline width • default reading face|
|T4|WorkSans 700|WorkSans 400|52 / 24 / 16|0|Closest headline rhythm • short descriptions|
|T5|IBMPlexSans 700|Carlito 400|50 / 25 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|Jost 700|DMMono 400|48 / 24 / 16|0|Higher contrast in the hook • default reading face|
|T7|WorkSans 700|IBMPlexSans 400|52 / 25 / 16|0|Closest headline rhythm • extended captions|
|T8|IBMPlexSans 700|WorkSans 400|50 / 24 / 16|0|Alternative headline width • short descriptions|
|T9|Jost 700|Carlito 400|48 / 25 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|SpaceGrotesk 700|DMMono 400|52 / 24 / 16|0|Change of stem weight • default reading face|
|T11|WorkSans 700|Inter 400|52 / 24 / 16|0|Closest headline rhythm • compact lines|
|T12|IBMPlexSans 700|IBMPlexSans 400|50 / 25 / 16|0|Alternative headline width • extended captions|
|T13|Jost 700|WorkSans 400|48 / 24 / 16|0|Higher contrast in the hook • short descriptions|
|T14|SpaceGrotesk 700|Carlito 400|52 / 25 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|Manrope 700|DMMono 400|50 / 24 / 16|0|Secondary voice for campaigns • default reading face|
|T16|WorkSans 700|Lato 400|52 / 25 / 16|0|Closest headline rhythm • short labels|
|T17|IBMPlexSans 700|Inter 400|50 / 24 / 16|0|Alternative headline width • compact lines|
|T18|Jost 700|IBMPlexSans 400|48 / 25 / 16|0|Higher contrast in the hook • extended captions|
|T19|SpaceGrotesk 700|WorkSans 400|52 / 24 / 16|0|Change of stem weight • short descriptions|
|T20|Manrope 700|Carlito 400|50 / 25 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|IBMPlexSans 700|Lato 400|50 / 25 / 16|0|Alternative headline width • short labels|
|T22|Jost 700|Inter 400|48 / 24 / 16|0|Higher contrast in the hook • compact lines|
|T23|SpaceGrotesk 700|IBMPlexSans 400|52 / 25 / 16|0|Change of stem weight • extended captions|
|T24|Manrope 700|WorkSans 400|50 / 24 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|Jost 700|Lato 400|48 / 25 / 16|0|Higher contrast in the hook • short labels|
|T26|SpaceGrotesk 700|Inter 400|52 / 24 / 16|0|Change of stem weight • compact lines|
|T27|Manrope 700|IBMPlexSans 400|50 / 25 / 16|0|Secondary voice for campaigns • extended captions|
|T28|SpaceGrotesk 700|Lato 400|52 / 25 / 16|0|Change of stem weight • short labels|
|T29|Manrope 700|Inter 400|50 / 24 / 16|0|Secondary voice for campaigns • compact lines|
|T30|Manrope 700|Lato 400|50 / 25 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Kraft plain|0|0|0|0|
|Kraft keyline|1|0|0|0|
|Kraft inset|2|0|0|0.04|
|Kraft offset|0|4|0|0|
|Kraft soft|1|0|5|0.07|
|Kraft double|1|2|0|0.03|

### 5 · Layout

Build a map across 45% of portrait height or 52% of wide width. Keep stops inside a 13% map inset. Contours remain behind every waypoint.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Kraft master|C1|T1|1|1|1|1|
|Kraft quiet|C2|T2|2|0.92|0.89|0.65|
|Kraft impact|C3|T3|4|1.07|1.12|1.1|
|Kraft close|C5|T5|3|1.04|0.95|1.15|
|Kraft air|C4|T6|5|0.9|1|0.75|
|Kraft edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Which stop comes first? | Five delivery notes arrive out of order.
Group by town. | AI drafts a list for the driver to check.


---

## S13 · Keep

Yellow landscape poster

Protected elements include monument, charcoal sky, yellow solar disc. Exclude paper tear, red UI, luxury scripts. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Atmosphere → monumental landscape → contrast wash → rising headline window → star → side annotation

- **scenes** — tower and clouds
- **transition** — sun eclipse
- **lowerThird** — Slope annotation
- **callout** — Twin marker
- **chart** — gradient altitude
- **kinetic** — Horizon divides
- **background** — monument
- **icon** — eight ray star

Supply a tall charcoal landscape with the yellow sky disc already positioned behind the subject.

The artwork opens over 24 frames. The title clock lags by 2 frames and the caption clock by 4. The exit window lasts 15 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFFFFF|#CDCBC1|#FFDA0A|#191917|#101010|17.61|
|Porcelain|#F7F7F7|#CCCAC0|#DFBF0C|#121211|#101010|17.5|
|Dense|#DCDCDC|#C9C7BC|#FFDF2C|#191917|#101010|12.84|
|Washed|#E8E8E8|#CAC8BE|#BFA40E|#151514|#101010|14.91|
|Tinted stock|#FFFFFF|#CDCBC1|#FFDA0A|#312D16|#101010|13.84|
|Proof|#FFFFFF|#CDCBC1|#FFDC16|#0E0E0C|#101010|19.32|
|Low sun|#F1F1F1|#CBC9BF|#FFE13B|#393415|#101010|11.09|
|Soft grain|#E1E1E1|#C9C7BD|#EECC0B|#181816|#101010|13.6|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is horizon divides.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Manrope 700|Inter 400|60 / 23 / 16|-1|Closest headline rhythm • default reading face|
|T2|Manrope 700|DMSans 400|60 / 24 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|Inter 700|Inter 400|58 / 23 / 16|-1|Alternative headline width • default reading face|
|T4|Manrope 700|WorkSans 400|60 / 23 / 16|-1|Closest headline rhythm • short descriptions|
|T5|Inter 700|DMSans 400|58 / 24 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|DMSans 400|Inter 400|56 / 23 / 16|-1|Higher contrast in the hook • default reading face|
|T7|Manrope 700|Lato 400|60 / 24 / 16|-1|Closest headline rhythm • extended captions|
|T8|Inter 700|WorkSans 400|58 / 23 / 16|-1|Alternative headline width • short descriptions|
|T9|DMSans 400|DMSans 400|56 / 24 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|Raleway 700|Inter 400|60 / 23 / 16|-1|Change of stem weight • default reading face|
|T11|Manrope 700|Manrope 400|60 / 23 / 16|-1|Closest headline rhythm • compact lines|
|T12|Inter 700|Lato 400|58 / 24 / 16|-1|Alternative headline width • extended captions|
|T13|DMSans 400|WorkSans 400|56 / 23 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|Raleway 700|DMSans 400|60 / 24 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|Lato 700|Inter 400|58 / 23 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|Manrope 700|Carlito 400|60 / 24 / 16|-1|Closest headline rhythm • short labels|
|T17|Inter 700|Manrope 400|58 / 23 / 16|-1|Alternative headline width • compact lines|
|T18|DMSans 400|Lato 400|56 / 24 / 16|-1|Higher contrast in the hook • extended captions|
|T19|Raleway 700|WorkSans 400|60 / 23 / 16|-1|Change of stem weight • short descriptions|
|T20|Lato 700|DMSans 400|58 / 24 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|Inter 700|Carlito 400|58 / 24 / 16|-1|Alternative headline width • short labels|
|T22|DMSans 400|Manrope 400|56 / 23 / 16|-1|Higher contrast in the hook • compact lines|
|T23|Raleway 700|Lato 400|60 / 24 / 16|-1|Change of stem weight • extended captions|
|T24|Lato 700|WorkSans 400|58 / 23 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|DMSans 400|Carlito 400|56 / 24 / 16|-1|Higher contrast in the hook • short labels|
|T26|Raleway 700|Manrope 400|60 / 23 / 16|-1|Change of stem weight • compact lines|
|T27|Lato 700|Lato 400|58 / 24 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|Raleway 700|Carlito 400|60 / 24 / 16|-1|Change of stem weight • short labels|
|T29|Lato 700|Manrope 400|58 / 23 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|Lato 700|Carlito 400|58 / 24 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Slate plain|0|0|0|0|
|Slate keyline|1|0|0|0|
|Slate inset|2|0|0|0.04|
|Slate offset|0|4|0|0|
|Slate soft|1|0|5|0.07|
|Slate double|1|2|0|0.03|

### 5 · Layout

Keep the tower between two dark margins when wide. When tall use a full-height crop with the disc below the hook. Anchor the note above the lower fade.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Slate master|C1|T1|1|1|1|1|
|Slate quiet|C2|T2|2|0.92|0.89|0.65|
|Slate impact|C3|T3|4|1.07|1.12|1.1|
|Slate close|C5|T5|3|1.04|0.95|1.15|
|Slate air|C4|T6|5|0.9|1|0.75|
|Slate edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

After closing time | A visitor asks about tomorrow’s tours.
Ready by morning | AI drafts an answer from the published timetable.


---

## S14 · Sovereign

Cinematic founder poster

Protected elements include red axis, formal portrait, monumental contrast serif. Exclude mountain paths, torn panels, sticker icons. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Cream surround → central portrait → lower fade → split-ink headline → credit plaque → rule

- **scenes** — fictional founder
- **transition** — vertical red gate
- **lowerThird** — Credit block
- **callout** — Signature
- **chart** — credit columns
- **kinetic** — Masthead descends
- **background** — red axis
- **icon** — rose diamond

A centred vertical portrait needs a red centre band spanning about 40% of the image. Use a fictional or cleared subject.

The artwork opens over 20 frames. The title clock lags by 2 frames and the caption clock by 4. The exit window lasts 16 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#FFF5E7|#DCC6B5|#E74241|#120F10|#101010|17.67|
|Porcelain|#F7EDDF|#DBC5B4|#C93B3A|#0D0B0C|#ffffff|16.94|
|Dense|#DBD2C7|#D7C2B1|#EA5B58|#120F10|#101010|12.76|
|Washed|#E7DED2|#D9C4B2|#AB3433|#0F0D0E|#ffffff|14.55|
|Tinted stock|#FFF5E7|#DCC6B5|#E74241|#281415|#101010|16.21|
|Proof|#FFF5E7|#DCC6B5|#E84B49|#0A0809|#101010|18.51|
|Low sun|#F1E7DA|#DAC5B3|#EC6662|#301617|#101010|13.72|
|Soft grain|#E0D7CB|#D8C3B1|#D73E3D|#110E0F|#ffffff|13.49|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is masthead descends.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|BodoniModa 700|Lato 400|76 / 24 / 16|-1|Closest headline rhythm • default reading face|
|T2|BodoniModa 700|Manrope 400|76 / 25 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|PlayfairDisplay 700|Lato 400|74 / 24 / 16|-1|Alternative headline width • default reading face|
|T4|BodoniModa 700|Inter 400|76 / 24 / 16|-1|Closest headline rhythm • short descriptions|
|T5|PlayfairDisplay 700|Manrope 400|74 / 25 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|CormorantGaramond 700|Lato 400|72 / 24 / 16|-1|Higher contrast in the hook • default reading face|
|T7|BodoniModa 700|DMSans 400|76 / 25 / 16|-1|Closest headline rhythm • extended captions|
|T8|PlayfairDisplay 700|Inter 400|74 / 24 / 16|-1|Alternative headline width • short descriptions|
|T9|CormorantGaramond 700|Manrope 400|72 / 25 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|Fraunces 700|Lato 400|76 / 24 / 16|-1|Change of stem weight • default reading face|
|T11|BodoniModa 700|WorkSans 400|76 / 24 / 16|-1|Closest headline rhythm • compact lines|
|T12|PlayfairDisplay 700|DMSans 400|74 / 25 / 16|-1|Alternative headline width • extended captions|
|T13|CormorantGaramond 700|Inter 400|72 / 24 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|Fraunces 700|Manrope 400|76 / 25 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|Eczar 700|Lato 400|74 / 24 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|BodoniModa 700|Carlito 400|76 / 25 / 16|-1|Closest headline rhythm • short labels|
|T17|PlayfairDisplay 700|WorkSans 400|74 / 24 / 16|-1|Alternative headline width • compact lines|
|T18|CormorantGaramond 700|DMSans 400|72 / 25 / 16|-1|Higher contrast in the hook • extended captions|
|T19|Fraunces 700|Inter 400|76 / 24 / 16|-1|Change of stem weight • short descriptions|
|T20|Eczar 700|Manrope 400|74 / 25 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|PlayfairDisplay 700|Carlito 400|74 / 25 / 16|-1|Alternative headline width • short labels|
|T22|CormorantGaramond 700|WorkSans 400|72 / 24 / 16|-1|Higher contrast in the hook • compact lines|
|T23|Fraunces 700|DMSans 400|76 / 25 / 16|-1|Change of stem weight • extended captions|
|T24|Eczar 700|Inter 400|74 / 24 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|CormorantGaramond 700|Carlito 400|72 / 25 / 16|-1|Higher contrast in the hook • short labels|
|T26|Fraunces 700|WorkSans 400|76 / 24 / 16|-1|Change of stem weight • compact lines|
|T27|Eczar 700|DMSans 400|74 / 25 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|Fraunces 700|Carlito 400|76 / 25 / 16|-1|Change of stem weight • short labels|
|T29|Eczar 700|WorkSans 400|74 / 24 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|Eczar 700|Carlito 400|74 / 25 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Crimson plain|0|0|0|0|
|Crimson keyline|1|0|0|0|
|Crimson inset|2|0|0|0.04|
|Crimson offset|0|4|0|0|
|Crimson soft|1|0|5|0.07|
|Crimson double|1|2|0|0.03|

### 5 · Layout

The red spine runs through the centre. Place the masthead within the upper 24% and the signature in the bottom quarter. Keep the eyes uncovered.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Crimson master|C1|T1|1|1|1|1|
|Crimson quiet|C2|T2|2|0.92|0.89|0.65|
|Crimson impact|C3|T3|4|1.07|1.12|1.1|
|Crimson close|C5|T5|3|1.04|0.95|1.15|
|Crimson air|C4|T6|5|0.9|1|0.75|
|Crimson edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Your name. | Your clients expect your voice.
Your call. | AI drafts the reply. You decide what goes out.


---

## S15 · Relief

High altitude telemetry

Protected elements include icy terrain, red pins, instrument lines. Exclude paper contour route, product sketch, brush. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Graphite field → terrain relief → ticks → pin pulses → two readouts → scan line

- **scenes** — alpine terrain
- **transition** — scanner dropout
- **lowerThird** — Telemetry readout
- **callout** — Coordinate flag
- **chart** — signal ladder
- **kinetic** — Scan from summit
- **background** — icy terrain
- **icon** — reticle

Use an isolated tall terrain model on dark graphite. Pin positions are illustrative.

The artwork opens over 14 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 9 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the dark base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#F1F9FF|#C1D4E5|#FF3745|#101D28|#101010|16.06|
|Porcelain|#E9F1F7|#C1D3E4|#DE3341|#0C151D|#ffffff|16.12|
|Dense|#CFD8DF|#BDD0E1|#FD525F|#101D28|#101010|11.84|
|Washed|#DAE3EA|#BFD1E2|#BC303D|#0E1922|#ffffff|13.68|
|Tinted stock|#F1F9FF|#C1D4E5|#FF3745|#29202B|#101010|14.77|
|Proof|#F1F9FF|#C1D4E5|#FE414E|#091016|#101010|17.98|
|Low sun|#E4ECF2|#C0D2E3|#FC5E6A|#31212C|#101010|12.7|
|Soft grain|#D4DCE3|#BED1E1|#ED3543|#0F1B26|#101010|12.57|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is scan from summit.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|IBMPlexSans 700|DMMono 400|55 / 22 / 16|1|Closest headline rhythm • default reading face|
|T2|IBMPlexSans 700|IBMPlexSans 400|55 / 23 / 16|1|Closest headline rhythm • alternate reading rhythm|
|T3|BarlowCondensed 700|DMMono 400|53 / 22 / 16|1|Alternative headline width • default reading face|
|T4|IBMPlexSans 700|WorkSans 400|55 / 22 / 16|1|Closest headline rhythm • short descriptions|
|T5|BarlowCondensed 700|IBMPlexSans 400|53 / 23 / 16|1|Alternative headline width • alternate reading rhythm|
|T6|Oswald 700|DMMono 400|51 / 22 / 16|1|Higher contrast in the hook • default reading face|
|T7|IBMPlexSans 700|Inter 400|55 / 23 / 16|1|Closest headline rhythm • extended captions|
|T8|BarlowCondensed 700|WorkSans 400|53 / 22 / 16|1|Alternative headline width • short descriptions|
|T9|Oswald 700|IBMPlexSans 400|51 / 23 / 16|1|Higher contrast in the hook • alternate reading rhythm|
|T10|SpaceGrotesk 700|DMMono 400|55 / 22 / 16|1|Change of stem weight • default reading face|
|T11|IBMPlexSans 700|Manrope 400|55 / 22 / 16|1|Closest headline rhythm • compact lines|
|T12|BarlowCondensed 700|Inter 400|53 / 23 / 16|1|Alternative headline width • extended captions|
|T13|Oswald 700|WorkSans 400|51 / 22 / 16|1|Higher contrast in the hook • short descriptions|
|T14|SpaceGrotesk 700|IBMPlexSans 400|55 / 23 / 16|1|Change of stem weight • alternate reading rhythm|
|T15|Manrope 700|DMMono 400|53 / 22 / 16|1|Secondary voice for campaigns • default reading face|
|T16|IBMPlexSans 700|DMSans 400|55 / 23 / 16|1|Closest headline rhythm • short labels|
|T17|BarlowCondensed 700|Manrope 400|53 / 22 / 16|1|Alternative headline width • compact lines|
|T18|Oswald 700|Inter 400|51 / 23 / 16|1|Higher contrast in the hook • extended captions|
|T19|SpaceGrotesk 700|WorkSans 400|55 / 22 / 16|1|Change of stem weight • short descriptions|
|T20|Manrope 700|IBMPlexSans 400|53 / 23 / 16|1|Secondary voice for campaigns • alternate reading rhythm|
|T21|BarlowCondensed 700|DMSans 400|53 / 23 / 16|1|Alternative headline width • short labels|
|T22|Oswald 700|Manrope 400|51 / 22 / 16|1|Higher contrast in the hook • compact lines|
|T23|SpaceGrotesk 700|Inter 400|55 / 23 / 16|1|Change of stem weight • extended captions|
|T24|Manrope 700|WorkSans 400|53 / 22 / 16|1|Secondary voice for campaigns • short descriptions|
|T25|Oswald 700|DMSans 400|51 / 23 / 16|1|Higher contrast in the hook • short labels|
|T26|SpaceGrotesk 700|Manrope 400|55 / 22 / 16|1|Change of stem weight • compact lines|
|T27|Manrope 700|Inter 400|53 / 23 / 16|1|Secondary voice for campaigns • extended captions|
|T28|SpaceGrotesk 700|DMSans 400|55 / 23 / 16|1|Change of stem weight • short labels|
|T29|Manrope 700|Manrope 400|53 / 22 / 16|1|Secondary voice for campaigns • compact lines|
|T30|Manrope 700|DMSans 400|53 / 23 / 16|1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Radar plain|0|0|0|0|
|Radar keyline|1|0|0|0|
|Radar inset|2|0|0|0.04|
|Radar offset|0|4|0|0|
|Radar soft|1|0|5|0.07|
|Radar double|1|2|0|0.03|

### 5 · Layout

Reserve 59% of frame height as the terrain width. Route leaders from four points on the relief. Keep headlines above the second pin and place captions below the last pin.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Radar master|C1|T1|1|1|1|1|
|Radar quiet|C2|T2|2|0.92|0.89|0.65|
|Radar impact|C3|T3|4|1.07|1.12|1.1|
|Radar close|C5|T5|3|1.04|0.95|1.15|
|Radar air|C4|T6|5|0.9|1|0.75|
|Radar edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

A missing stop | One job has no delivery address.
Flag the gap | AI marks the incomplete job for dispatch.


---

## S16 · Lunarium

Classical celestial editorial

Protected elements include marble hand, orbital moon, lavender mist. Exclude red navigation pins, metallic dashboard, key. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Stone paper → celestial image → veils → phase sequence → inscription → orbital arc

- **scenes** — hand and moon
- **transition** — orbital dissolve
- **lowerThird** — Gallery inscription
- **callout** — Phase caption
- **chart** — moon phases
- **kinetic** — Phase rotation
- **background** — marble hand
- **icon** — crescent

Keep the moon close to the top fifth, with a raised marble hand beneath.

The artwork opens over 29 frames. The title clock lags by 2 frames and the caption clock by 4. The exit window lasts 21 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#231B25|#5F4E61|#744A82|#F3EDF4|#ffffff|14.53|
|Porcelain|#2A222C|#604F62|#866192|#F6F2F7|#ffffff|13.91|
|Dense|#423A44|#635265|#694375|#F3EDF4|#ffffff|9.49|
|Washed|#38303A|#615163|#9878A2|#F5F0F6|#101010|11.31|
|Tinted stock|#231B25|#5F4E61|#744A82|#E6DCE8|#ffffff|12.56|
|Proof|#231B25|#5F4E61|#70487D|#F9F5F9|#ffffff|15.5|
|Low sun|#2F2831|#605062|#64416F|#E1D6E4|#ffffff|10.17|
|Soft grain|#3E3640|#625164|#7E568B|#F4EEF5|#ffffff|10.18|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is phase rotation.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|PlayfairDisplay Italic 400|Lora 400|59 / 24 / 16|-1|Closest headline rhythm • default reading face|
|T2|PlayfairDisplay Italic 400|Lato 400|59 / 25 / 16|-1|Closest headline rhythm • alternate reading rhythm|
|T3|CormorantGaramond 700|Lora 400|57 / 24 / 16|-1|Alternative headline width • default reading face|
|T4|PlayfairDisplay Italic 400|Carlito 400|59 / 24 / 16|-1|Closest headline rhythm • short descriptions|
|T5|CormorantGaramond 700|Lato 400|57 / 25 / 16|-1|Alternative headline width • alternate reading rhythm|
|T6|BodoniModa 700|Lora 400|55 / 24 / 16|-1|Higher contrast in the hook • default reading face|
|T7|PlayfairDisplay Italic 400|Manrope 400|59 / 25 / 16|-1|Closest headline rhythm • extended captions|
|T8|CormorantGaramond 700|Carlito 400|57 / 24 / 16|-1|Alternative headline width • short descriptions|
|T9|BodoniModa 700|Lato 400|55 / 25 / 16|-1|Higher contrast in the hook • alternate reading rhythm|
|T10|Lora 700|Lora 400|59 / 24 / 16|-1|Change of stem weight • default reading face|
|T11|PlayfairDisplay Italic 400|DMSans 400|59 / 24 / 16|-1|Closest headline rhythm • compact lines|
|T12|CormorantGaramond 700|Manrope 400|57 / 25 / 16|-1|Alternative headline width • extended captions|
|T13|BodoniModa 700|Carlito 400|55 / 24 / 16|-1|Higher contrast in the hook • short descriptions|
|T14|Lora 700|Lato 400|59 / 25 / 16|-1|Change of stem weight • alternate reading rhythm|
|T15|PlayfairDisplay 700|Lora 400|57 / 24 / 16|-1|Secondary voice for campaigns • default reading face|
|T16|PlayfairDisplay Italic 400|Inter 400|59 / 25 / 16|-1|Closest headline rhythm • short labels|
|T17|CormorantGaramond 700|DMSans 400|57 / 24 / 16|-1|Alternative headline width • compact lines|
|T18|BodoniModa 700|Manrope 400|55 / 25 / 16|-1|Higher contrast in the hook • extended captions|
|T19|Lora 700|Carlito 400|59 / 24 / 16|-1|Change of stem weight • short descriptions|
|T20|PlayfairDisplay 700|Lato 400|57 / 25 / 16|-1|Secondary voice for campaigns • alternate reading rhythm|
|T21|CormorantGaramond 700|Inter 400|57 / 25 / 16|-1|Alternative headline width • short labels|
|T22|BodoniModa 700|DMSans 400|55 / 24 / 16|-1|Higher contrast in the hook • compact lines|
|T23|Lora 700|Manrope 400|59 / 25 / 16|-1|Change of stem weight • extended captions|
|T24|PlayfairDisplay 700|Carlito 400|57 / 24 / 16|-1|Secondary voice for campaigns • short descriptions|
|T25|BodoniModa 700|Inter 400|55 / 25 / 16|-1|Higher contrast in the hook • short labels|
|T26|Lora 700|DMSans 400|59 / 24 / 16|-1|Change of stem weight • compact lines|
|T27|PlayfairDisplay 700|Manrope 400|57 / 25 / 16|-1|Secondary voice for campaigns • extended captions|
|T28|Lora 700|Inter 400|59 / 25 / 16|-1|Change of stem weight • short labels|
|T29|PlayfairDisplay 700|DMSans 400|57 / 24 / 16|-1|Secondary voice for campaigns • compact lines|
|T30|PlayfairDisplay 700|Inter 400|57 / 25 / 16|-1|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Vellum plain|0|0|0|0|
|Vellum keyline|1|0|0|0|
|Vellum inset|2|0|0|0.04|
|Vellum offset|0|4|0|0|
|Vellum soft|1|0|5|0.07|
|Vellum double|1|2|0|0.03|

### 5 · Layout

The right column contains the sculpture. At portrait ratio the artwork reaches 64% width. Keep the left reading area pale and give the moon a full orbit.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Vellum master|C1|T1|1|1|1|1|
|Vellum quiet|C2|T2|2|0.92|0.89|0.65|
|Vellum impact|C3|T3|4|1.07|1.12|1.1|
|Vellum close|C5|T5|3|1.04|0.95|1.15|
|Vellum air|C4|T6|5|0.9|1|0.75|
|Vellum edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

An evening visit | A guest asks when the gallery closes.
An answer in draft | AI checks your opening hours for staff review.


---

## S17 · Vanishing Point

Architectural city sketch

Protected elements include street perspective, warm windows, converging guides. Exclude round product labels, dashboard, cast portrait. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

Drafting sheet → rising elevation → seven rays → five dimensions → set square → plaque

- **scenes** — street tower
- **transition** — perspective fold
- **lowerThird** — Street plaque
- **callout** — Level tag
- **chart** — window bays
- **kinetic** — Elevation rises
- **background** — street perspective
- **icon** — set square

Place the corner of the structure on its vertical centreline. Use ink with a narrow orange light source.

The artwork opens over 21 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 13 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#131C21|#6A3F1C|#E67812|#F6F3ED|#101010|15.6|
|Porcelain|#1B2428|#6B401D|#E88931|#F8F6F2|#101010|14.63|
|Dense|#353C40|#6E431F|#C86B14|#F6F3ED|#101010|10.13|
|Washed|#2A3235|#6D421E|#EA9A4F|#F7F5F0|#101010|12.0|
|Tinted stock|#131C21|#6A3F1C|#E67812|#F4E6D6|#101010|14.1|
|Proof|#131C21|#6A3F1C|#DB7313|#FAF9F5|#101010|16.4|
|Low sun|#21292D|#6C411D|#BC6615|#F4E2CE|#101010|11.7|
|Soft grain|#31383C|#6E431F|#E78122|#F7F4EE|#101010|10.86|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is elevation rises.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|Montserrat 700|WorkSans 400|56 / 23 / 16|0|Closest headline rhythm • default reading face|
|T2|Montserrat 700|DMMono 400|56 / 24 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|BarlowCondensed 700|WorkSans 400|54 / 23 / 16|0|Alternative headline width • default reading face|
|T4|Montserrat 700|IBMPlexSans 400|56 / 23 / 16|0|Closest headline rhythm • short descriptions|
|T5|BarlowCondensed 700|DMMono 400|54 / 24 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|SpaceGrotesk 700|WorkSans 400|52 / 23 / 16|0|Higher contrast in the hook • default reading face|
|T7|Montserrat 700|Carlito 400|56 / 24 / 16|0|Closest headline rhythm • extended captions|
|T8|BarlowCondensed 700|IBMPlexSans 400|54 / 23 / 16|0|Alternative headline width • short descriptions|
|T9|SpaceGrotesk 700|DMMono 400|52 / 24 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|Oswald 700|WorkSans 400|56 / 23 / 16|0|Change of stem weight • default reading face|
|T11|Montserrat 700|DMSans 400|56 / 23 / 16|0|Closest headline rhythm • compact lines|
|T12|BarlowCondensed 700|Carlito 400|54 / 24 / 16|0|Alternative headline width • extended captions|
|T13|SpaceGrotesk 700|IBMPlexSans 400|52 / 23 / 16|0|Higher contrast in the hook • short descriptions|
|T14|Oswald 700|DMMono 400|56 / 24 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|Jost 700|WorkSans 400|54 / 23 / 16|0|Secondary voice for campaigns • default reading face|
|T16|Montserrat 700|Inter 400|56 / 24 / 16|0|Closest headline rhythm • short labels|
|T17|BarlowCondensed 700|DMSans 400|54 / 23 / 16|0|Alternative headline width • compact lines|
|T18|SpaceGrotesk 700|Carlito 400|52 / 24 / 16|0|Higher contrast in the hook • extended captions|
|T19|Oswald 700|IBMPlexSans 400|56 / 23 / 16|0|Change of stem weight • short descriptions|
|T20|Jost 700|DMMono 400|54 / 24 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|BarlowCondensed 700|Inter 400|54 / 24 / 16|0|Alternative headline width • short labels|
|T22|SpaceGrotesk 700|DMSans 400|52 / 23 / 16|0|Higher contrast in the hook • compact lines|
|T23|Oswald 700|Carlito 400|56 / 24 / 16|0|Change of stem weight • extended captions|
|T24|Jost 700|IBMPlexSans 400|54 / 23 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|SpaceGrotesk 700|Inter 400|52 / 24 / 16|0|Higher contrast in the hook • short labels|
|T26|Oswald 700|DMSans 400|56 / 23 / 16|0|Change of stem weight • compact lines|
|T27|Jost 700|Carlito 400|54 / 24 / 16|0|Secondary voice for campaigns • extended captions|
|T28|Oswald 700|Inter 400|56 / 24 / 16|0|Change of stem weight • short labels|
|T29|Jost 700|DMSans 400|54 / 23 / 16|0|Secondary voice for campaigns • compact lines|
|T30|Jost 700|Inter 400|54 / 24 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Facade plain|0|0|0|0|
|Facade keyline|1|0|0|0|
|Facade inset|2|0|0|0.04|
|Facade offset|0|4|0|0|
|Facade soft|1|0|5|0.07|
|Facade double|1|2|0|0.03|

### 5 · Layout

Lock the perspective apex at one third height. Use the right 42% for the building in wide format. Let unlabelled guidelines bleed, keeping type on paper.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Facade master|C1|T1|1|1|1|1|
|Facade quiet|C2|T2|2|0.92|0.89|0.65|
|Facade impact|C3|T3|4|1.07|1.12|1.1|
|Facade close|C5|T5|3|1.04|0.95|1.15|
|Facade air|C4|T6|5|0.9|1|0.75|
|Facade edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Before you quote | A brief lists the site but leaves out the area.
Ask for dimensions | AI highlights missing details for the estimator.


---

## S18 · Optical Bench

Product pencil drawing

Protected elements include graphite hatching, clean stock, concentric lens. Exclude saturated lighting, cinematic portrait, torn edge. Design limits are specific to this package. No V5 scene or combined recipe is loaded.

### 1 · Components

White stock → horizontal draft mask → mechanical plate → lens arcs → dimension → legend

- **scenes** — unbranded camera
- **transition** — aperture close
- **lowerThird** — Drawing legend
- **callout** — Dimension note
- **chart** — caliper lengths
- **kinetic** — Draft then focus
- **background** — graphite hatching
- **icon** — aperture

Match the placed lens to the registration rings at 73% across and 62% down the drawing window.

The artwork opens over 18 frames. The title clock lags by 4 frames and the caption clock by 8. The exit window lasts 11 frames. Cubic deceleration uses 1 − (1 − t)³ and smooth transitions use 3t² − 2t³, with local masks and phase overrides in scene.js. Frame numbers assume 30 fps. Time normalized inside each beat drives ambient movement. Text, chapter marks and overlays may hold during the outgoing wipe. Use straight cuts between beats.

### 2 · Colour

Keep the light base. Do not invert the source. Primary carries the headline on neutral, secondary supports detail and accent marks the local motif. On-accent is the paired ink. Contrast is calculated on solid colours only. Restrict new imagery to the stated composition.

|Local palette|Primary|Secondary|Accent|Neutral|On-accent|Primary ratio|
|---|---|---|---|---|---|---|
|Source|#202123|#5E6063|#4C5053|#FDFDFC|#ffffff|15.83|
|Porcelain|#28292B|#5F6164|#65686B|#FEFEFD|#ffffff|14.43|
|Dense|#414244|#626467|#46494C|#FDFDFC|#ffffff|9.88|
|Washed|#363739|#606366|#7E8082|#FDFDFC|#101010|11.71|
|Tinted stock|#202123|#5E6063|#4C5053|#EAEBEA|#ffffff|13.48|
|Proof|#202123|#5E6063|#4A4E51|#FEFEFD|#ffffff|15.97|
|Low sun|#2D2E30|#5F6265|#434749|#E4E5E4|#ffffff|10.76|
|Soft grain|#3D3E3F|#616467|#595D60|#FDFDFC|#ffffff|10.53|

### 3 · Type

The first eight entries are the local shortlist in preference order. Alternatives explore five display and six supporting voices. Pairs are ranked by proximity to the preferred display and body order, not by audience-test performance. Baseline sizes are title, supporting line and small label in logical units. Double at 1080. Tracking is in logical units for headlines. Text fitting shrinks to its box. Always inspect small copy before export. Kinetic direction is draft then focus.

|ID|Display and weight|Body and weight|Sizes|Tracking|Use|
|---|---|---|---|---|---|
|T1|SpaceGrotesk 700|DMMono 400|51 / 23 / 16|0|Closest headline rhythm • default reading face|
|T2|SpaceGrotesk 700|IBMPlexSans 400|51 / 24 / 16|0|Closest headline rhythm • alternate reading rhythm|
|T3|IBMPlexSans 700|DMMono 400|49 / 23 / 16|0|Alternative headline width • default reading face|
|T4|SpaceGrotesk 700|WorkSans 400|51 / 23 / 16|0|Closest headline rhythm • short descriptions|
|T5|IBMPlexSans 700|IBMPlexSans 400|49 / 24 / 16|0|Alternative headline width • alternate reading rhythm|
|T6|WorkSans 700|DMMono 400|47 / 23 / 16|0|Higher contrast in the hook • default reading face|
|T7|SpaceGrotesk 700|Lato 400|51 / 24 / 16|0|Closest headline rhythm • extended captions|
|T8|IBMPlexSans 700|WorkSans 400|49 / 23 / 16|0|Alternative headline width • short descriptions|
|T9|WorkSans 700|IBMPlexSans 400|47 / 24 / 16|0|Higher contrast in the hook • alternate reading rhythm|
|T10|Manrope 700|DMMono 400|51 / 23 / 16|0|Change of stem weight • default reading face|
|T11|SpaceGrotesk 700|DMSans 400|51 / 23 / 16|0|Closest headline rhythm • compact lines|
|T12|IBMPlexSans 700|Lato 400|49 / 24 / 16|0|Alternative headline width • extended captions|
|T13|WorkSans 700|WorkSans 400|47 / 23 / 16|0|Higher contrast in the hook • short descriptions|
|T14|Manrope 700|IBMPlexSans 400|51 / 24 / 16|0|Change of stem weight • alternate reading rhythm|
|T15|Inter 700|DMMono 400|49 / 23 / 16|0|Secondary voice for campaigns • default reading face|
|T16|SpaceGrotesk 700|Carlito 400|51 / 24 / 16|0|Closest headline rhythm • short labels|
|T17|IBMPlexSans 700|DMSans 400|49 / 23 / 16|0|Alternative headline width • compact lines|
|T18|WorkSans 700|Lato 400|47 / 24 / 16|0|Higher contrast in the hook • extended captions|
|T19|Manrope 700|WorkSans 400|51 / 23 / 16|0|Change of stem weight • short descriptions|
|T20|Inter 700|IBMPlexSans 400|49 / 24 / 16|0|Secondary voice for campaigns • alternate reading rhythm|
|T21|IBMPlexSans 700|Carlito 400|49 / 24 / 16|0|Alternative headline width • short labels|
|T22|WorkSans 700|DMSans 400|47 / 23 / 16|0|Higher contrast in the hook • compact lines|
|T23|Manrope 700|Lato 400|51 / 24 / 16|0|Change of stem weight • extended captions|
|T24|Inter 700|WorkSans 400|49 / 23 / 16|0|Secondary voice for campaigns • short descriptions|
|T25|WorkSans 700|Carlito 400|47 / 24 / 16|0|Higher contrast in the hook • short labels|
|T26|Manrope 700|DMSans 400|51 / 23 / 16|0|Change of stem weight • compact lines|
|T27|Inter 700|Lato 400|49 / 24 / 16|0|Secondary voice for campaigns • extended captions|
|T28|Manrope 700|Carlito 400|51 / 24 / 16|0|Change of stem weight • short labels|
|T29|Inter 700|DMSans 400|49 / 23 / 16|0|Secondary voice for campaigns • compact lines|
|T30|Inter 700|Carlito 400|49 / 24 / 16|0|Secondary voice for campaigns • short labels|

### 4 · Surfaces

The local caption or panel carries these variants. Each changes border width, hard offset, added corner radius and veil opacity. Material, glow and illustration texture stay tied to the source.

|Treatment|Rule|Lift|Radius added|Veil|
|---|---|---|---|---|
|Graphite plain|0|0|0|0|
|Graphite keyline|1|0|0|0|
|Graphite inset|2|0|0|0.04|
|Graphite offset|0|4|0|0|
|Graphite soft|1|0|5|0.07|
|Graphite double|1|2|0|0.03|

### 5 · Layout

The optical drawing sits in a horizontal band or occupies the right 56% of landscape. Preserve white paper beyond the guide ends. Reserve the lower left for a right-angle legend.

Use a 540-unit short side. Wide uses 960 × 540, vertical 540 × 960, square 540 × 540 and feed 540 × 675. Start with a 5% horizontal and 6% vertical text inset. These are design guides. Secondary folios may sit outside. Use the actual destination preview to check changing social controls, subtitles and cropping. Preserve empty space around the title. Shorten long copy before reducing type. Keep a single point per beat.

### 6 · Variations

Choose a local recipe, then adjust only supported controls. JSON uses zero-based palette 0–7, type 0–29 and surface 0–5. Title scale 0.90–1.07. Speed 0.86–1.14 changes the transition duration inside each beat. Detail 0.60–1.15 controls mark weight or size. The subject, silhouette and treatment must pass the source rules even after replacement. A program cannot determine whether a new picture satisfies the art direction.

|Recipe|Colour|Type|Surface|Scale|Speed|Detail|
|---|---|---|---|---|---|---|
|Graphite master|C1|T1|1|1|1|1|
|Graphite quiet|C2|T2|2|0.92|0.89|0.65|
|Graphite impact|C3|T3|4|1.07|1.12|1.1|
|Graphite close|C5|T5|3|1.04|0.95|1.15|
|Graphite air|C4|T6|5|0.9|1|0.75|
|Graphite edition|C7|T8|6|0.96|1.08|0.9|

### 7 · Example

Which lens? | A customer wants to hire a camera kit.
Check the kit list. | AI finds the accessories listed for that rental.


---
