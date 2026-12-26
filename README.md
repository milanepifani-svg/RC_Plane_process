## RC_Plane_process<br>
**Process on me making an RC plane, buying electronics and building the frame.**

## Reasearch Process

# Picking the right compnents
For my research I first started by looking at the needed components. For this I watched two videos :
- **[HOW RC AIRPLANES WORK (Intro to RC Electronics for Beginners)](https://www.youtube.com/watch?v=8-lqaNBlaDs)** Explains what components are needed for an RC plane.
- **[Michael Wargo Instruction: Batteries. Choosing the right battery. All you need to know.](https://www.youtube.com/watch?v=DRv_TM98sJM&t)** Explains what batteries are best depending on the size of the plane.

Since this is my first time making something like this I will start by making a small plane. In addition, upon a bit more reasearch, the heavieast i can make a plane without having to declare it is 250g, so i would ideally want to be under this threshold to avoid having to spend extra time doing paperwork required to register it.<br>
If I want to be under 250g I should aim for around 150g for just the components, this should give me enough leeway on the frame.

**Parts I decided on :**
- Battery : LiPo 2s 1500 mAh (~88g) (https://www.amazon.ca/dp/B08694SJG4)
- Motor : Brushless motor, 1806 2280kv (~20g) (https://www.amazon.ca/dp/B0HS9PNTZ6)
- ESC : 20 A brushless (~30g) (https://www.amazon.ca/dp/B0D39GNNWK)
- Servos : 3.7g servos (3.7g each) (https://www.amazon.ca/dp/B0GZ3M879C)
- XT60 Female to T Dean Male Plug Connector(~7g) (https://www.amazon.ca/dp/B0GP8X5ZV1)
- Reciever : 6 Channel reciever (~8g) (https://www.amazon.ca/dp/B07GS6HXQP)

This brings us to a total of around 160g with two servos, leaving us with 140 grams to build the frame.

# Frame<br>
**Using Claude AI to help me with the frame size**<br>
To build the frame we need a proper weight to cm² area of wingsize. I first asked Claude AI to build me the frame, it gave me all the numbers/sizes as well as made me a model : 

*Claude AI values :*

Materials : 

- Foam	43g
- Glue	8g
- Skewer spars	4g
- Tape	4g
- Pushrods and control horns	5g
- Motor mount	3g
- Total	245.4g


Piece	Quantity	Size (mm)

- Wing halves	2	400 × 150
- Fuselage sides	2	600 long, 60 tall at the front, tapering from behind the wing to 25 at the tail
- Fuselage top and bottom	2	600 × 40, trimmed to fit
- Horizontal stabilizer	1	300 × 80, rear 25 is the elevator
- Vertical fin	1	110 tall, 130 at the base, 70 at the top, rear 35 is the rudder

MODEL : https://milanepifani-svg.github.io/RC_Plane_process/Plane-Model.html

**Verify Numbers From Claude AI**<br>

Using this site I can verify the numbers Claude gave me : https://www.ericrobbrc.com/airplane-designer?span=31.5&style=trainer&cells=2&motor=1806&ar=5.3&wt=8.8&fuse=23.6 <br>
When plugging in all the values Claude gave me the website gives back : wing loading - thrust - balance point - power ratio, as well as a target value for each category.

Values for each category and their target values : 

                |Value      | Target Value
_________________________________________________________
- wing loading  : 6.8 oz/ft²| 5-8 (for easy slow landings)
- thrust/weight : 1.27:1    | 0.7 : 1
- balance point : 1.6"      | 1.5-1.8"
- power ratio   : 96 W/lb   | 80w/lb <

| Piece | Quantity | Size (mm) |
| --- | --- | --- |
| Wing halves | 2 | 400 × 150 |
| Fuselage sides | 2 | 600 long, 60 tall at the front, tapering from behind the wing to 25 at the tail |
| Fuselage top and bottom | 2 | 600 × 40, trimmed to fit |
| Horizontal stabilizer | 1 | 300 × 80, rear 25 is the elevator |
| Vertical fin | 1 | 110 tall, 130 at the base, 70 at the top, rear 35 is the rudder |


This verifies the numbers that Claude AI gave us, it's now safe to proceed with these sizes.

