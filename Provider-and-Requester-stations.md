# Provider Stations
When placing a provider station, you are presented with the following popup:

![image](https://github.com/user-attachments/assets/e3b37139-c91c-46af-b48c-d8c80083c914)

Do not treat this as having any sort of default values. Factorio doesn't allow for that properly.
For an explanation of groups, go [here](https://github.com/Opinionated-Blueprints/10-Books-Full-of-Rails/wiki/Groups).
You can leave `Base Prority` at 50, this is a pretty situational setting that you probably won't ever need to touch and if you do, you know it.
If you're not building a stacker, leave `max train limit` at 1. If you are, add the number of stacker bays dedicated to this station to the train limit.
Set `Cargo Wagons` to the number of cargo wagons the trains this station will service have.
`Cargo Wagon Slots` - vanilla cargo wagons ones have 40 slots, so chances are you can just leave it as is (unless we get quality cargo wagons at some point).

Here's an example of a properly set up provider station:

![image](https://github.com/user-attachments/assets/67dde998-cb52-4228-bd71-b9fa2f60bd9a)

`Group` is set to the `Signal 6` virtual signal because I'm using 2-4-0 trains which have a total length of 6.
I leave `Base Priority` at 50 because it doesn't really matter here.
`Train Limit` is 4 because I have 3 stacker spots set up for this station, so 1+3=4.
`Cargo Wagons` is 4 because I'm using 2-4-0 trains (4 being the number of cargo wagons)
I leave `Cargo Wagon Slots` at 40 because I'm playing vanilla factorio and using the basic vanilla cargo wagons.

I'd use a similar setup for my crude oil station, but to separate trains for solids and fluids into different groups, I set the group to the uncommon quality `Signal 6` instead:

![image](https://github.com/user-attachments/assets/732e7099-d3b9-463c-a11d-c306eb6e9f12)


# Requesters

The story for requesters is similar to providers, though there is more to do in the popup:

![image](https://github.com/user-attachments/assets/3535562b-3037-4f64-83c5-72a16c0cc374)

Now you also need to specify which item you want to request at this station and provide information about the buffer, here's a close-up of it:

![image](https://github.com/user-attachments/assets/15d73428-39bd-4ee0-b396-32eeed63266b)

And now, lets set the parameters:

![image](https://github.com/user-attachments/assets/f6c9764a-dacf-4626-a527-7452efbc39ab)

Each of the cargo wagons in the screenshot has 4 chests next to it, so I'll set `Buffer Chests per wagon` to 4. If I had placed the buffer on both sides of the station, it would be 8, and possibly some other number if you chose a different buffer.

The stacker I'm using has 3 waiting bays for trains, but there's a significant stretch of rail on the U-Turn before the station that's long enough to house 2 additional 6-car trains, so I can actually store 5 trains there. Therefore `Max Train Limit` = station + stackers = 1+5 = 6. Note that if I had 2 different stations there, I would not be able to use this as a train waiting on that U-Turn could block another trying to enter a different station that freed up before the one the train on the U-Turn is trying to get to.

I'm using the common quality steel chests and as such I will keep `Buffer Chest Slots` at 48. If you use higher-quality chests, you should increase this appropriately.

And here's a fluid requester for comparison:

![image](https://github.com/user-attachments/assets/a09c2415-952f-4420-9b64-9ce357da28de)

Here I set the storage tanks per wagon to 8, since each wagon is connected to 8 storage tanks

# Mixed items

If you're into the factorio quality system, you may have thought of transporting quality items via trains and realised you may need to set up dedicated providers and requesters for each quality level, which would be quite daunting. Well, fear not, since this system supports mixed items natively. You can load a mixed set of items at a provider, and the train will go to all the requesters one by one to unload its cargo at the correct stations. There are no dedicated blueprints nor settings. Just let load the items at a provider - preferably mixed, you can do that with a [belt balancer](https://www.factorio.school/view/-ML5RsMXhj7tnbbzs02H) - and make sure you have requesters for each item. Stack sizes don't matter either.

https://github.com/user-attachments/assets/10637a6c-0557-41d8-8419-f7956b758b5f

This isn't limited to just quality of course. If you have a subfactory producing a bunch of different outputs or byproducts or items spoiling in buffers or even the train itself, this system will handle all of it with 0 extra work besides ensuring you have all the requester stations to actually output it.

# What do all the circuits do?

In both provider and requester stations, the combinators are tasked with dynamically adjusting the train limit and priority to increase the efficiency of the network. They do this by scanning the contents of the station's buffer and calculating the number of full trains the station can service. For a provider, it will set the train limit to the number of full trainloads currently available, and for requesters, it will be how many more trainloads the buffer can fit. They will not set the train limit above the `Max Train Limit` cap that you set when placing them. Additionally, for providers, their train limit will also be at minimum 1, since otherwise, trains would have to wait at a depot but why do that when they can just wait at the provider? 

Both stations will also adjust their priority, by adding to the `Base Priority` the number of trains they can service, so similar to the train limit, but without the cap. This ensures that providers that are most full and requesters that are most empty will be given priority.

The provider station for solids has more circuitry - this isn't exactly some additional functionality, but a necessary measure to properly calculate the train limit in case it's used for mixed items with potentially differing stack sizes.