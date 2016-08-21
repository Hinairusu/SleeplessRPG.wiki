Here is a list of the stats of a character and what they will do.

# **Base Stats**
* Strength, defined by integer named 'str', initially set to 8.  
* Dexterity, defined by integer named 'dex', initially set to 8.  
* Constitution, defined by integer named 'con', initially set to 8.  
* Intelligence, defined by integer named 'intel', initially set to 8.  
* Wisdom, defined by integer named 'wis', initially set to 8.  
* Charisma, defined by integer named 'cha', initially set to 8.  
* Luck, defined by integer named 'luck', intially set to 8.  
* Level, defined by integer named 'level', initially set to 1.  

# **Derived Stats**
* Magic Attack, defined by integer named 'matk', initially set to 0.  
* Magic Defence, defined by integer named 'mdef', initially set to 0.  
* Physical Attack, defined by integer named 'patk', initially set to 0.  
* Physical Defence, defined by integer named 'pdef', intially set to 0.  
* Current HP, defined by integer named 'cHP', initially set to 0.  
* Maximum HP, defined by integer named 'mHP', initially set to 1.  
* Current MP, defined by integer named 'cMP', initially set to 0.  
* Maximum MP, defined by integer named 'mMP', initially set to 0.  

# **Status Stats**
* A boolean to check if the character is alive, default set to true.  
* A boolean to check if the character is a mage, default set to false.  

# **Current Code**
This is what the current code looks like  
  

    namespace Sleepless_Dreams
    {
        public class Character
        {
            //fixed stats imported elsewhere
            public int str = 8;
            public int dex = 8;
            public int con = 8;
            public int intel = 8;
            public int wis = 8;
            public int cha = 8;
            public int luck = 8;
            public int level = 1;
            public bool isAlive = true;
            public bool isMage = false;

            //below here starts at 0, [calculated later]
            public int matk = 0;
            public int mdef = 0;
            public int patk = 0;
            public int pdef = 0;
            public int cHP = 1;
            public int cmHP = 1;
            public int cMP = 0;
            public int cmMP = 0;

            public int DamageCalc(int dmg)
            {
                this.cHP -= dmg;
                if (this.cHP <= 0)
                {
                    this.cHP = 0;
                    this.isAlive = false;
                }

                return this.cHP;
            }
        
            public int patkCalc() //Physcial Attack
            {
                this.patk = this.str + (this.dex / 2);

                return this.patk;
            }
        }
    }