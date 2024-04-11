# Premise
With Dragonflight Season 3, Nnoggie who makes MDT has resorted to combining floors so that all enemies would be visible from a single map view, rather than having enemies split across multiple floors. For MDT this is the default and only view available. For Keystone.guru, I still want both views to be available (split floors and facade, as I call them).

This document outlines how the process works and how you can make a new dungeon support facades as well.

# How Keystone.guru handles facades
Since the MDT mapping is leading, I have to convert MDT's version of a mapping into a split floor myself. For this page I will take the Ruby Life Pools as an example, since that's literally what I'm converting right now while writing the documentation. MDT presents me with the mapping as follows:

![image](https://github.com/Wotuu/keystone.guru/assets/811809/f02cb41c-8c15-4d50-95b7-98bf007885bf)

This is all the info I have. Meaning, I have a single floor with enemies spread across the map. Enemies are not put on "floor 1" or "floor 2", no, they are all on a singular floor. Since I do want all enemies and elements of the map spread across their actual floors I have to go and split it up.

## Floor Unions
In order to tackle this problem, I have created a new element called a Floor Union. On the facade view you can add this Floor Union as a way of saying "this is how the original floor is projected on the facade view". You can place the Floor Union where you want, then size it up properly and rotate it how you want. Then, when it's time to translate an MDT position to a Keystone.guru position (migrate it to the proper floor) it will look at these Floor Unions and then determine which floor it should go into. Since this may still be a bit vague, here's overlaid images from the Halls of Infusion to demonstrate this:

<figure>
  <img
  src="https://github.com/Wotuu/keystone.guru/assets/811809/6eb2dd8e-dee8-4250-ab2b-14d57caabe29"
  alt="The beautiful MDN logo.">
  <figcaption>Plain MDT combined view</figcaption>
</figure>


![image](https://github.com/Wotuu/keystone.guru/assets/811809/f3563fe6-3e39-4ce6-9182-5f27f117a3c7)
Second floor overlaid on top of the MDT combined view

![image](https://github.com/Wotuu/keystone.guru/assets/811809/0c3d84a2-2209-4a77-a889-7fa4365e4ff4)
Floor Unions & Floor Union Areas in the mapping

## Floor Union Areas