## **How use Internal Skill**

Select from list Internal Skill


## **How add new level of Internal Skill**
_Attention! This function is not official supporting - any update can reset or delete any changes._

Enter correctly value to text box and click 'save'

## **How add new Internal Skill**
_Attention! This function is not official supporting - any update can reset or delete any changes._

Create a new file: `name of internal skill.ins`
or copy ready file (`Example.ins`)

Add or edit in file:

`[Main]`

`Inner_sect = Emei (1)` - name sect of inner (Emei, Jianghu, Vagrand etc) and value of Tier Internal Skill (1-6 for sects)

`Inner_att = Yin/Soft` - attribute of inner (Yin/Soft, Yang/Hard, Tai Chi)

`Default_lvl = 36` - default main level - this value must be exist in this file on Section ( [lvl] ). Program use this value when load selected Internal Skill.

`[36]` - level of Internal Skill, can be used in `Default_lvl`

`Inner_brawn=17` - value of brawn

`Inner_dexterity=9` - value of dexterity

`Inner_breath=58` - value of breath

`Inner_spirit=52` - value of spirit

`Inner_stamina=38` - value of stamina

`Inner_hp=2100` - value of Maxymum Hit Points (HP)

`Inner_en=560` - value of Maxymum energy (Internal power, mana)

`Inner_mpe=1730` - value of Maxymum Parry Endurance

`Inner_isd=50` - value of Internal Skill Defence (1 point = 10 point for: Yin, Yang, Hard, Soft)