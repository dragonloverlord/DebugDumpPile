
# **Complete List of Valid AIC Values in ACNH v3.0.3**


## **Core & Main Island Controllers**

• **Normal** — Standard villager/NPC outdoor & general AI (NPC_ID/AIC:Normal/AIF:AI_NPC_Normal).  
• **Indoor** — Interior room villager AI (NPC_ID/AIC:Indoor/AIF:AI_NPC_Indoor).  
• **Outdoor** — Explicit outdoor AI (NPC_ID/AIC:Outdoor/AIF:AI_NPC_Outdoor).  
• **Special** — Special visitor / facility NPC AI (NPC_ID/AIC:Special/AIF:EventflowID).  
• **Activity** — Group/event activity AI (NPC_ID/AIC:Activity/AIF:EventflowID).  
• **Demo** — Cutscene / announcement / demo AI (NPC_ID/AIC:Demo/AIF:EventflowID).  
• **Dream** — Luna / Dream Island visitor & player AI (NPC_ID/AIC:Dream/AIF:AI_NPC_Dream).  
• **MysteryTour** — Nook Miles Mystery Tour villager AI (NPC_ID/AIC:MysteryTour/AIF:AI_NPC_MysteryTour).  
• **CloudIsland** — Slumber / Cloud Island AI (NPC_ID/AIC:CloudIsland/AIF:AI_NPC_CloudIsland).  

## **Character-Specific Controllers**

• **Totakeke** — K.K. Slider live performance AI (tkka/AIC:Totakeke/AIF:AI_NPC_Tkk).  
• **DJKK** — DJ K.K. festival AI (tkkB/AIC:DJKK/AIF:AI_NPC_Tkk_Wherearen).  
• **Gst** — Wisp (gstA / gstB) spirit AI (gstA/AIC:Gst/AIF:AI_NPC_Gst).  
• **Seo** — Pascal (seo) swimming/scallop AI (seo/AIC:Seo/AIF:AI_NPC_Seo).  

## **Facility, Shop & Event Controllers**

• **Facility** — General facility interior AI (NPC_ID/AIC:Facility/AIF:AI_NPC_Facility).  
• **CafeCustomer** — The Roost café customer AI (NPC_ID/AIC:CafeCustomer/AIF:AI_NPC_MuseumCafeCustomer).  
• **Camp** — Campsite visitor AI (NPC_ID/AIC:Camp/AIF:AI_NPC_Camp).  
• **PhotoStudio** — Harv's Island Photopia AI (NPC_ID/AIC:PhotoStudio/AIF:EventflowID).  
• **DemoPhotoStudio** — Photopia cutscene/ceremony AI (NPC_ID/AIC:DemoPhotoStudio/AIF:EventflowID).  
• **JuneBride** — Reese & Cyrus Wedding Season studio AI (NPC_ID/AIC:JuneBride/AIF:EventflowID).  
• **JuneBrideAfterParty** — Wedding Season reception/party AI (NPC_ID/AIC:JuneBrideAfterParty/AIF:EventflowID).  
• **Coordinate** — Villager house exterior/interior remodeling AI (NPC_ID/AIC:Coordinate/AIF:AI_NPC_CoordinateHouse).  
• **CoordinateRco** — Tom Nook (rco) remodeling consultation AI (rco/AIC:CoordinateRco/AIF:AI_NPC_CoordinateHouse).  

## **Happy Home Paradise (Wherearen) Controllers**

• **WherearenMainField** — HHP main archipelago beach/plaza AI (NPC_ID/AIC:WherearenMainField/AIF:AI_NPC_Wherearen).  
• **WherearenVisitor** — HHP vacation home client/visitor AI (NPC_ID/AIC:WherearenVisitor/AIF:AI_NPC_Wherearen).  
• **WherearenHouse** — HHP vacation home interior AI (NPC_ID/AIC:WherearenHouse/AIF:AI_NPC_WherearenHouse).  
• **WherearenGarden** — HHP vacation home yard/exterior AI (NPC_ID/AIC:WherearenGarden/AIF:AI_NPC_WherearenGarden).  
• **WherearenFacility** — HHP school/hospital/restaurant/café/apparel AI (NPC_ID/AIC:WherearenFacility/AIF:EventflowID).  
• **DemoWherearenFacility** — HHP facility completion ceremony AI (NPC_ID/AIC:DemoWherearenFacility/AIF:AI_NPC_Common).  
• **WherearenParty** — HHP facility/office celebration party AI (NPC_ID/AIC:WherearenParty/AIF:EventflowID).  
• **WherearenInspect** — HHP Happy Home Network tour/inspection AI (NPC_ID/AIC:WherearenInspect/AIF:EventflowID).  
• **WherearenEditPlayer** — Player avatar controller during HHP room/yard decorating (NpcPlayer/AIC:WherearenEditPlayer/AIF:EventflowID).  

## **Resort Hotel Controllers (v3.0 Update)**

• **HotelFacility** — Resort hotel lobby/facility AI (NPC_ID/AIC:HotelFacility/AIF:AI_NPC_HotelFacility).  
• **HotelIndoor** — Resort hotel room interior AI (NPC_ID/AIC:HotelIndoor/AIF:AI_NPC_HotelIndoor).  
• **HotelWandering** — Hotel guest wandering AI (NPC_ID/AIC:HotelWandering/AIF:AI_NPC_HotelWandering).  
• **HotelCafeCustomer** — Hotel café customer AI (NPC_ID/AIC:HotelCafeCustomer/AIF:AI_NPC_HotelCafeCustomer).  
• **HotelEditOfficer** — Kapp'n/staff hotel room edit officer AI (kpm/AIC:HotelEditOfficer/AIF:AI_NPC_Kpm_Edit).  
• **HotelEditVip** — Hotel VIP room guest AI (NPC_ID/AIC:HotelEditVip/AIF:AI_NPC_HotelEditVIP). 

## **Examples**

• **``bey/AIC:Special/AIF:AI_NPC_Bey_Visit``** — Spawn C.J. as a visitor with fish quest, buy/sell, and model making.  
• **``chy/AIC:Special/AIF:AI_NPC_Chy_Visit``** — Spawn Flick as a visitor with bug buy/sell and model making.  
• **``rcm/AIC:Special/AIF:AI_NPC_Rcm``** — Spawn Timmy as a shopkeeper with buy/sell, turnip market, and hot item features.  
• **``gstA/AIC:Gst/AIF:AI_NPC_Gst``** — Spawn Wisp as a visitor with spirit pieces hunt / normal quest (Only appears at correct time / buggy).  
• **``crd00/AIC:Indoor/AIF:AI_NPC_Indoor``** — Spawn Alfonso (Alligator villager 0) as a villager in a house (assumes identity of towns villager 0 AKA acts, talks, and counts as the first villager in your town / assumed villager identity can't be changed to my knowledge).  

To use in BYML file you'd paste the following beneath ``3cbaa541:`` in your BYML of choice:

```   
    - 6be92e19: !l 1
      90dcd485: {2814d70c: 130.00000, 3dbac09d: 180.00000, dd29f651: 0.00000}  
      a1ddf1de: !u 3791976492
      dcfc7603: !u 3262127627
      e46fbfe4: bey/AIC:Special/AIF:AI_NPC_Bey_Visit
```

Replace values as needed and make sure to change the values of ``90dcd485:`` to good XYZ coordinates for your NPC to spawn at in the room / stage less they spawn off-screen, underground, etc.

---
**NPC_ID** = tgr01, cat05, etc##  
**EventflowID** = Name of Eventflow to Use AKA typically AI_NPC_(NPC_ID)_Etc or similar. Just search RomFS/EventFlow/* of your game dump for likely candidates.