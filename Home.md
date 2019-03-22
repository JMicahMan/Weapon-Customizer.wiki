| Juan .M Manzanares |
|:---                |
| s188041            |
| Intro to C#        |


##I. Requirements

1. Description of Problem
    **Name**: CustWeaps
    **Problem Statment**: Make a weapon customizer 
    **Problem Specifications**: Use winforms to create a weapon customizer for the Phoniex Command tabletop rpg

2. Input Information

    Varies between Forms

3. Output Information

    A .json file with everything the user has inputted into the Forms


4. User Interface Information

    Varies between Forms


##II. Design

Instruction

[Insert screenshots]


System Architecture 

|+ AssualtRifles

 |+ SetValueForRifle
 
 |+ AssualtRifles
 
 |+ button1_Click


|+ BattleRifles

 |+ SetValueForRifle
 
 |+ BattleRifle
 
 |+ button1_Click

|+ SMGs : Form

 |+ SetValueForRifle
 
 |+ SMGs
 
 |+ button1_Click


|+ LMGs

 |+ SetValueForRifle
 
 |+ LMGs
 
 |+ button1_Click


|+ Shotguns

 |+ SetValueForRifle
 
 |+ Shotguns
 
 |+ button1_Click


|+ SniperRifles

 |+ SetValueForRifle
 
 |+ SniperRifles
 
 |+ button1_Click


|+ Automatics

 |+ SetValueForRifle
 
 |+ Automatics
 
 |+ button1_Click



|+ Revolvers

 |+ SetValueForRifle
 
 |+ Revolver
 
 |+ button1_Click


|+ BaseWeapon

 |+ BaseWeapon
 
 |+ weaponChoice_Click
 
 |+ Load_Click
 
 |+ comboBox1_SelectedIndexChanged
 
 |+ assualtRiflesToolStripMenuItem_Click
 
 |+ battleRiflesToolStripMenuItem_Click
 
 |+ sMGsToolStripMenuItem_Click
 
 |+ lMGsGPMGsToolStripMenuItem_Click
 
 |+ shotgunsToolStripMenuItem_Click
 
 |+ sniperRiflesToolStripMenuItem_Click



|+ Form2

 |+ SetValueForRifle
 
 |+ SetValueForRifle2
 
 |+ SetValueForRifle3
 
 |+ SetValueForRifle4
 
 |+ SetValueForRifle5
 
 |+ Form2
 
 |+ Continue_Click

|+ Form3

 |+ Form3
 
 |+ button1_Click
 
 |+ automaticToolStripMenuItem_Click
 
 |+ revolversToolStripMenuItem_Click



|+ Form4

 |+ SetValueForRifle
 
 |+ SetValueForRifle2
 
 |+ SetValueForRifle3
 
 |+ SetValueForRifle4
 
 |+ Form4
 
 |+ Continue_Click


|+ Form5

 |+ Form5
 
 |+ Finish_Click
 
 |+ Save_Click
 
 |+ UserData



|+ sideArmAttachments

 |+ SetValueForRifle
 
 |+ SetValueForRifle2
 
 |+ sideArmAttachments
 
 |+ button1_Click



|+ sideArmMods

 |+ SetValueForRifle
 
 |+ SetValueForRifle2
 
 |+ SetValueForRifle3
 
 |+ SetValueForRifle4
 
 |+ sideArmMods
 
 |+ button1_Click



|+ Sidearms

 |+ Sidearms
 
 |+ button1_Click
 
 |+ automaticToolStripMenuItem_Click
 
 |+ revolversToolStripMenuItem_Click



Class: AssualtRifles


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A
        



Class: Automatics

    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the sideArmMods Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: BattleRifles


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: Revolvers

    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1
        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the sideArmMods Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: LMGs

    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: Shotguns


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: SMGs

    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: SniperRifles


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: BaseWeapon


    Name: button1

        Description: Brings up the ContextMenuStrip

        Type: N/A

        Range of Acceptable Values: N/A


    Name: ContextMenuStrip

        Description: Holds the buttons that brings up all the main weapon Forms

        Type: N/A

        Range of Acceptable Values: string values 

   
    Name: assualtRiflesToolStripMenuItem

        Description: Brings up the AssualtRifles Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: battleRiflesToolStripMenuItem

        Description: Brings up the BattleRifles Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: sMGsToolStripMenuItem

        Description: Brings up the SMGs Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: lMGsGPMGsToolStripMenuItem

        Description: Brings up the LMGs Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: shotgunsToolStripMenuItem

        Description: Brings up the Shotguns Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: sniperRiflesToolStripMenuItem

        Description: Brings up the SniperRifles Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: Continue

        Description: Brings up the Form2 Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: Load

        Description: Brings up the Form6 Form

        Type: N/A

        Range of Acceptable Values: N/A





Class: Form2


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle2

        Description: Holds the string for the text that appears in comboBox2

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle3

        Description: Holds the string for the text that appears in comboBox3

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle4

        Description: Holds the string for the text that appears in comboBox4

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle5

        Description: Holds the string for the text that appears in comboBox5

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: index2

        Description: index for comboBox2

        Type: int

        Range of Acceptable Values: int values


    Name: index3

        Description: index for comboBox3

        Type: int

        Range of Acceptable Values: int values


    Name: index4

        Description: index for comboBox4

        Type: int

        Range of Acceptable Values: int values


    Name: index5

        Description: index for comboBox5

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox2

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox3

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox4

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox5

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: Continue

        Description: Brings up the Form4 Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: Form4


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle2

        Description: Holds the string for the text that appears in comboBox2

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle3

        Description: Holds the string for the text that appears in comboBox3

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle4

        Description: Holds the string for the text that appears in comboBox4

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: index2

        Description: index for comboBox2

        Type: int

        Range of Acceptable Values: int values


    Name: index3

        Description: index for comboBox3

        Type: int

        Range of Acceptable Values: int values


    Name: index4

        Description: index for comboBox4

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox2

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox3

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox4

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: Continue

        Description: Brings up the Sidearms Form

        Type: N/A

        Range of Acceptable Values: N/A    




Class: Sidearms


    Name: button1

        Description: Brings up the ContextMenuStrip

        Type: N/A

        Range of Acceptable Values: N/A


    Name: ContextMenuStrip

        Description: Holds the buttons that brings up all the sidearms Forms

        Type: N/A

        Range of Acceptable Values: string values    


    Name: automaticToolStripMenuItem

        Description: Brings up the Automatics Form

        Type: N/A

        Range of Acceptable Values: N/A


    Name: revolversToolStripMenuItem

        Description: Brings up the Revolvers Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: sideArmMods


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle2

        Description: Holds the string for the text that appears in comboBox2

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle3

        Description: Holds the string for the text that appears in comboBox3

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle4

        Description: Holds the string for the text that appears in comboBox4

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: index2

        Description: index for comboBox2

        Type: int

        Range of Acceptable Values: int values


    Name: index3

        Description: index for comboBox3

        Type: int

        Range of Acceptable Values: int values


    Name: index4

        Description: index for comboBox4

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox2

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox3

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox4

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the sideArmAttachments Form

        Type: N/A

        Range of Acceptable Values: N/A




Class: sideArmMods


    Name: SetValueForRifle

        Description: Holds the string for the text that appears in comboBox1

        Type: string

        Range of Acceptable Values: string values


    Name: SetValueForRifle2

        Description: Holds the string for the text that appears in comboBox2

        Type: string

        Range of Acceptable Values: string values


    Name: index

        Description: index for comboBox1

        Type: int

        Range of Acceptable Values: int values


    Name: index2

        Description: index for comboBox2

        Type: int

        Range of Acceptable Values: int values


    Name: comboBox1

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: comboBox2

        Description: Holds the strings that represent all the items in this catagory

        Type: N/A

        Range of Acceptable Values: string values


    Name: button1

        Description: Brings up the Form5 Form

        Type: N/A

        Range of Acceptable Values: N/A



Class: Form5


    Name: label1

        Description: holds the text that will be the text from the AssualtRifles.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label11

        Description: holds the text that will be the text from the BattleRifles.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label12

        Description: holds the text that will be the text from the SMGs.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label13

        Description: holds the text that will be the text from the LMGs.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label14

        Description: holds the text that will be the text from the Shotguns.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label15

        Description: holds the text that will be the text from the SniperRifles.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label2

        Description: holds the text that will be the text from the Form2.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label3

        Description: holds the text that will be the text from the Form2.SetValueForRifle2 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label4

        Description: holds the text that will be the text from the Form2.SetValueForRifle3 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label5

        Description: holds the text that will be the text from the Form2.SetValueForRifle4 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label6

        Description: holds the text that will be the text from the Form2.SetValueForRifle5 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label7

        Description: holds the text that will be the text from the Form4.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label8

        Description: holds the text that will be the text from the Form4.SetValueForRifle2 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label9

        Description: holds the text that will be the text from the Form4.SetValueForRifle3 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label10

        Description: holds the text that will be the text from the Form4.SetValueForRifle4 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label17

        Description: holds the text that will be the text from the Automatics.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label18

        Description: holds the text that will be the text from the Revolvers.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label19

        Description: holds the text that will be the text from the sideArmMods.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label20

        Description: holds the text that will be the text from the sideArmMods.SetValueForRifle2 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label21

        Description: holds the text that will be the text from the sideArmMods.SetValueForRifle3 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label22

        Description: holds the text that will be the text from the sideArmMods.SetValueForRifle4 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label23

        Description: holds the text that will be the text from the sideArmAttachments.SetValueForRifle Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: label24

        Description: holds the text that will be the text from the sideArmAttachments.SetValueForRifle2 Form

        Type: N/A

        Range of Acceptable Values: string values


    Name: UserData

        Description: holds the data for the .json file that will be saved

        Type: string

        Range of Acceptable Values: string Values


    Name: Save

        Description: Saves the customly made weapon as a json, overwrites last saved custom weapon json, can only save 1 custom weapon json at a time

        Type: N/A

        Range of Acceptable Values: N/A




Class: Form6

    Name: SavedGun

        Description: Writes the saved custom weapon .json to the text box;



##III. Implementation Documentation

```C#

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class AssualtRifles : Form
    {
 
        public static string SetValueForRifle = " ";
 
        public AssualtRifles()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
           
            
 
 
        }
 
 
        public void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            Form2 form2 = new Form2();
            form2.Show();
            
        }
 
       
    }
}

```

using System;

namespace CustWeaps 
{ 
partial class AssualtRifles
 {  ///
    /// Required designer variable.
    public System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>

    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    public void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "M16 : 5.56x45mm",
        "AKM : 7.62x39mm",
        "SKS : 7.62x39mm",
        "Mini-14 : 5.56x45mm",
        "H&K 33 : 5.56x45mm",
        "H&K 32 : 7.62x39mm",
        "Galil : 5.56x45mm",
        "CAR-15 : 5.56x45mm",
        "AUG : 5.56x45mm",
        "FNC : 5.56x45mm",
        "AK-74 : 5.45x39mm",
        "AKS : 7.62x39mm",
        "AKS-74U : 5.45x39mm",
        "VZ-58 : 7.62x39mm",
        "T65 : 5.56x45mm",
        "IMBEL MD : 5.56x45mm",
        "SG 540 : 5.56x45mm",
        "SG 540 : 5.6x45mm GP90",
        "AR-70 : 5.56x45mm",
        "AR-180 : 5.56x45mm",
        "M17S : 5.56x45mm",
        "K1 : 5.56x45mm",
        "K2 : 5.56x45mm",
        "M76 : 5.56x45mm",
        "M76: 7.62x39mm",
        "LAR : 7.62x39mm",
        "C7 : 5.56x45mm",
        "Model L : 5.56x45mm",
        "Stoner 63 : 5.56x45mm",
        "AMD-65 : 7.62x39mm",
        "MAS-223 : 5.56x45mm",
        "Rasheed : 7.62x39mm",
        "VZ-52 : 7.62x39mm",
        "CAL : 5.56x45mm",
        "Franchi 641 : 5.56x45mm",
        "STG 44 : 8x33mm",
        "STG 45 : 8x33mm"});
        this.comboBox1.Location = new System.Drawing.Point(255, 182);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(297, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 1;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // AssualtRifles
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "AssualtRifles";
        this.Text = "AssualtRifles";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    public System.Windows.Forms.ComboBox comboBox1;
    public System.Windows.Forms.Button button1;
}
 
```

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class BattleRifles : Form
    {
 
        public static string SetValueForRifle = "  ";
 
        public BattleRifles()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
 
        }
 
 
        public void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            Form2 form2 = new Form2();
            form2.Show();
 
        }
 
 
    }
}
 
```
 
using System;

namespace CustWeaps 
{ 
  partial class BattleRifles 
   {
     /// Required designer variable.
         private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>

    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "FAL : 7.62x51mm",
        "G3 : 7.62x51mm",
        "M14 : 7.62x51mm",
        "AR-10 : 7.62x51mm",
        "LAR : 7.62x51mm",
        "BM-59 : 7.62x51mm",
        "Galil SAR : 7.62x51mm",
        "SG 542 : 7.62x51mm",
        "LF-59 : 7.62x51mm",
        "FN 49 : 7.62x51mm",
        "FN 49 : .30-06",
        "FN 49 : 7x57mm",
        "FN 49 : 8x57mm",
        "FN49 : 7.65x53mmR",
        "MAS-49 : 7.5x54mm",
        "MAS-49 : 7.62x51mm",
        "PSL : 7.62x54mmR",
        "PSL : 7.62x51mm",
        "SG 510 : 7.5x55mm",
        "SG 510 : 7.62x51mm",
        "AG/42 : 6.5x55mm",
        "AG/42 : 8x57mm",
        "M1 Garand : .30-06",
        "1941 Johnson : .30-06",
        "SVT-40 : 7.62x54mmR",
        "G43 : 8x57mm",
        "Mauser 98k : 8x57mm",
        "Mauser 98k : 7x57mm",
        "Mauser 98k : .30-06",
        "Mauser 98k : 7.62x51mm",
        "Mosin-Nagant M44 : 7.62x54mmR",
        "Madsen M47 : .30-06",
        "Madsen M47 : 7.62x51mm",
        "Madsen M47 : 7x57mm",
        "Lee Enfield No. 4 : .303",
        "Lee Enfield No. 4 : 7.62x51mm",
        "P14 : .303",
        "MAS-36 : 7.5x54mm",
        "K31 : 7.5x55mm",
        "Type 44 Arisaka : 6.5x50mmSR",
        "Type 99 Arisaka : 7.7x58mm",
        "Springfield M1903 : .30-06",
        "M1917 : .30-06",
        "M1894 : 6.5x55mm",
        "1891/38 Carcano : 6.5x52mm",
        "M38 Carcano : 7.35x51mm",
        "FR-3 : 7.62x51mm",
        "FR-3 : 7x57mm",
        "FR-3 : 8x57mm",
        "FN M1935 : 7.65x53mmR"});
        this.comboBox1.Location = new System.Drawing.Point(247, 190);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(299, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // BattleRifles
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "BattleRifles";
        this.Text = "BattleRifles";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}
 
```

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class LMGs : Form
    {
 
        public static string SetValueForRifle = "";
 
        public LMGs()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
 
        }
 
 
        public void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            Form2 form2 = new Form2();
            form2.Show();
 
        }
 
 
    }
}

```
 
namespace CustWeaps
 { partial class LMGs
 { 
/// Required designer variable.
     private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>

    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "M60 : 7.62x51mm",
        "PKM : 7.62x54mmR",
        "FN MAG : 7.62x51mm",
        "FM Minimi : 5.56x45mm",
        "KAC LAMG : 7.62x51mm",
        "KAC LAMG : 5.56x45mm",
        "MAS-AAT : 7.5x54mm",
        "MAS-AAT : 7.62x51mm",
        "Madsen Saetter : 7.62x51mm",
        "Madsen Saetter : .30-06",
        "VZ-59 : 7.62x54mmR",
        "MG3 : 7.62x51mm",
        "RPD : 7.62x39mm",
        "Ameli : 5.56x45mm",
        "H&K 21 : 7.62x51mm",
        "H&K 23 : 5.56x45mm",
        "Stoner 63 : 5.56x45mm",
        "RPK : 7.62x39mm",
        "RPK-74 : 5.45x39mm",
        "MG42 : 8x57mm",
        "MG34 : 8x57mm",
        "BREN : .303",
        "BREN : 7.62x51mm",
        "BREN : 7.62x54mmR",
        "BREN : 7.62x39mm",
        "ZB-26 : 8x57mm",
        "ZB-26 : 7x57mm",
        "ZB-26 : .30-06",
        "ZB-26 : 7.62x51mm",
        "ZB-26 : 7.62x54mmR",
        "ZB-26 : 7.65x53mmR",
        "FM-24/29 Chatellerault : 7.5x54mm",
        "FM-24/29 Chatellerault : 7.62x51mm",
        "BAR : .30-06",
        "BAR : 6.5x55mm",
        "Mendoza RM-2 : 7x57mm",
        "Mendoza RM-2 : .30-06",
        "Mendoza RM-2 : 7.62x51mm"});
        this.comboBox1.Location = new System.Drawing.Point(246, 195);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(312, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // LMGs
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "LMGs";
        this.Text = "LMGs";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}
 
```

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class Shotguns : Form
    {
 
        public static string SetValueForRifle = "  \n";
 
        public Shotguns()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
 
        }
 
 
        public void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            Form2 form2 = new Form2();
            form2.Show();
 
        }
 
 
    }
}
 
```

namespace CustWeaps { partial class Shotguns { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "Winchester 1897 : 12 Gauge",
        "Winchester 1200 : 12 Gauge",
        "Stevens 520/620 : 12 Gauge",
        "Stevens 77E : 12 Gauge",
        "Remington 10 : 12 Gauge",
        "Remington 31 : 12 Gauge",
        "Remington 870 : 12 Gauge",
        "Mossberg 500 : 12 Gauge",
        "Beretta 1200FPT : 12 Gauge",
        "Ithaca 37 : 12 Gauge",
        "PM-5 : 12 Gauge",
        "Franchi SPAS 12 : 12 Gauge",
        "Franchi SPAS 15 : 12 Gauge",
        "Remington 1100 : 12 Gauge",
        "Remington 11 : 12 Gauge",
        "Auto 5 : 12 Gauge",
        "Benelli 121 : 12 Gauge",
        "S&W Super 12 : 12 Gauge",
        "High Standard 10 : 12 Gauge",
        "Armsel Striker : 12 Gauge",
        "USAS 12 : 12 Gauge"});
        this.comboBox1.Location = new System.Drawing.Point(259, 199);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(324, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // Shotguns
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "Shotguns";
        this.Text = "Shotguns";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}

```
 
using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class SniperRifles : Form
    {
 
        public static string SetValueForRifle = "  \n";
 
        public SniperRifles()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
 
        }
 
 
        public void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            Form2 form2 = new Form2();
            form2.Show();
 
        }
 
 
    }
}

```
 
namespace CustWeaps { partial class SniperRifles { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "L42A1 : 7.62x51mm",
        "L42A1 : .303",
        "Winchester 70 : 7.62x51mm",
        "Winchester 70 : .300 Win. Mag.",
        "Winchester 70 : .30-06",
        "Winchester 70 : .243",
        "Winchester 70 : .22-250",
        "Winchester 70 : 5.56x45mm",
        "Winchester 70 : 6mm Rem.",
        "Winchester 70 : 7mm Rem. Mag.",
        "Winchester 70 : 7mm08",
        "Winchester 70 : 6.5x55mm",
        "Winchester 70 :  7x57mm",
        "Howa 1500 : 7.62x51mm",
        "Howa 1500 : 5.56x45mm",
        "Howa 1500 : .204",
        "Howa 1500 : .22-250",
        "Howa 1500 : .30-06",
        "Howa 1500 : .300 Win. Mag.",
        "Howa 1500 : 6.5x55mm",
        "Howa 1500 : .375 Ruger",
        "Remington 700 : 7.62x51mm",
        "Remington 700 : .30-06",
        "Remington 700 : .300 Win. Mag.",
        "Remington 700 : 5.56x45mm",
        "Remington 700 : 6mm Rem.",
        "Remington 700 : 7mm Rem. Mag.",
        "Remington 700 : 7mm08",
        "Remington 700 : .243",
        "Remington 700 : .22-250",
        "Hunsqvarna 1600 : 6.5x55mm",
        "Hunsqvarna 1600 : 7.62x51mm",
        "Hunsqvarna 1600 : 7mm08",
        "Hunsqvarna 1600 : .243",
        "Hunsqvarna 1600 : .30-06",
        "Hunsqvarna 1600 : 8x57mm",
        "Hunsqvarna 1600 : 7x57mm",
        "Hunsqvarna 1600 : 9.3x62mm",
        "Hunsqvarna 1600 : .416 Rigby",
        "Hunsqvarna 1600 : 7.5x55mm",
        "FN 30-11 : 7.62x51mm",
        "SIG Sauer SSG 2000 : 7.62x51mm",
        "SIG Sauer SSG 2000 : 7.5x55mm",
        "SIG Sauer SSG 2000 : .300 Win. Mag.",
        "FRF2 : 7.62x51mm",
        "FRF2 : 7.5x54mm",
        "P&H M82 : 7.62x51mm",
        "P&H M85 : 7.62x51mm",
        "SAKO TRG-21 : 7.62x51mm",
        "SAKO TRG-21 : .260",
        "Steyr SSG 69 : 7.62x51mm",
        "Steyr SSG 69 : .243",
        "Steyr SSG 69 : .22-250",
        "Accuarcy International PM : 7.62x51mm",
        "Accuarcy International PM : .300 Win. Mag.",
        "SAKO TRG-41 : .338 Lapua Mag.",
        "SAKO TRG-41 : .300 Win. Mag.",
        "Zastava M76 : 8x57mm",
        "M21 : 7.62x51mm",
        "SVD : 7.62x54mmR",
        "SVD : 7.62x51mm",
        "M89SR : 7.62x51mm",
        "M25 : 7.62x51mm",
        "Barret M82 : .50 BMG",
        "H&K PSG1 : 7.62x51mm",
        "Walther 2000 :  .300 Win. Mag.",
        "Walther 2000 :  7.5x55mm",
        "Walther 2000 :  7.62x51mm"});
        this.comboBox1.Location = new System.Drawing.Point(230, 187);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(349, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // SniperRifles
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "SniperRifles";
        this.Text = "SniperRifles";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}
 
```

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
    public partial class Automatics : Form
    {
        public static string SetValueForRifle = "";
 
        public Automatics()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;
 
            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }
            SetValueForRifle = comboBox1.Text;
        }
 
        private void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;
 
            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            sideArmMods armMods = new sideArmMods();
            armMods.Show();
 
        }
    }
}
 
 ```

namespace CustWeaps { partial class Automatics { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "1911 : .45 ACP",
        "1911 : 9x19mm",
        "1911 : 10x25mm",
        "1911 : .22lr",
        "Hi-Power : 9x19mm",
        "Walther P38 : 9x19mm",
        "Radom : 9x19mm",
        "TT-33 : 7.62x25mm",
        "P08 Luger : 9x19mm",
        "PM Makarov : 9x18mm",
        "PM Makarov : .380 ACP",
        "Walther PPK : .32 ACP",
        "Walther PPK : .380 ACP",
        "CZ-82 : 9x18mm",
        "CZ-82 : .380 ACP",
        "P64 : 9x18mm",
        "P64 : .380 ACP",
        "SIG Sauer P230 : .380 ACP",
        "SIG Sauer P230 : .32 ACP",
        "Mauser HSc : .32 ACP ",
        "Mauser HSc : .380 ACP",
        "Ortgies : .32 ACP",
        "Ortgies : .25 ACP",
        "Ortgies : .380 ACP",
        "Ruger MK II : .22lr",
        "PA-63 : 9x18mm",
        "PA-63 : .380 ACP",
        "KG-9 : 9x19mm",
        "Beretta 416 : .25 ACP",
        "Beretta Cheetah : .380 ACP",
        "Beretta Cheetah : .32 ACP",
        "Beretta Cheetah : .22lr",
        "Beretta Jetfire : .22lr",
        "Beretta Jetfire : .25 ACP",
        "1903 : .32 ACP",
        "1903 : .380 ACP",
        "1910 : .380 ACP",
        "1910 : .32 ACP",
        "FN Baby Browning : .25 ACP",
        "LWS 32 : .32 ACP",
        "APS : 9x18mm",
        "Lercker : .25 ACP",
        "CZ-75 :  9x19mm",
        "CZ-75 : 10x25mm",
        "S&W 59 :  9x19mm",
        "S&W 39 : 9x19mm",
        "ASP :  9x19mm",
        "CZ-52 : 7.62x25mm",
        "SIG Sauer P210 :  9x19mm",
        "SIG Sauer P220 :  9x19mm",
        "SIG Sauer P220 : .45 ACP",
        "SIG Sauer P220 : 10x25mm",
        "SIG Sauer P226 :  9x19mm",
        "SIG Sauer P229 :  9x19mm",
        "Steyr GB :  9x19mm",
        "Ruger P85 :  9x19mm",
        "Beretta 51 :  9x19mm",
        "Beretta 92 :  9x19mm",
        "Glock 17 :  9x19mm",
        "Glock 19 :  9x19mm",
        "H&K P7 :  9x19mm",
        "H&K P7 : .45 ACP",
        "H&K P9 :  9x19mm",
        "H&K P9 : .45 ACP",
        "Walther P5 :  9x19mm",
        "Obergon : .45 ACP",
        "Benelli B76 :  9x19mm"});
        this.comboBox1.Location = new System.Drawing.Point(268, 215);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(264, 21);
        this.comboBox1.TabIndex = 1;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // Automatics
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "Automatics";
        this.Text = "Automatics";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}
 
```
 
using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
    public partial class Revolvers : Form
    {
        public static string SetValueForRifle = "";
 
        public Revolvers()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;
 
            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }
 
            SetValueForRifle = comboBox1.Text;
 
        }
 
        private void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;
 
            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }
 
            SetValueForRifle = comboBox1.Text;
 
            Hide();
            sideArmMods armMods = new sideArmMods();
            armMods.Show();
        }
    }
}

``` 
 
namespace CustWeaps { partial class Revolvers { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.button1 = new System.Windows.Forms.Button();
        this.SuspendLayout();
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "S&W 10 : .38 Spc.",
        "Colt PPS :  .38 Spc.",
        "Webley MKIV : .38 S&W",
        "Colt 1917 : .45 ACP",
        "S&W 1917 : .45 ACP",
        "Webley MKII : .455 Webley",
        "Webley MKII : .45 ACP",
        "S&W 36 :  .38 Spc.",
        "Colt Detective Spc. :  .38 Spc.",
        "S&W 3 : .44 S&W",
        "S&W 3 : .44 Rus.",
        "S&W 3 : .44 Sco.",
        "S&W 3 : .44-40 Win.",
        "S&W 3 : .44 Spc.",
        "Colt SAA : .45 LC",
        "Colt SAA : .44 Spc.",
        "Colt SAA : .357 Mag.",
        "Colt SAA :  .38 Spc.",
        "S&W Airweight :  .38 Spc.",
        "S&W Bodyguard :  .38 Spc.",
        "Colt Trooper MKIII : .357 Mag.",
        "Colt Trooper MKIII :  .38 Spc.",
        "S&W 27 : .357 Mag.",
        "S&W 27 :  .38 Spc.",
        "Ruger Redhawk : .357 Mag.",
        "Ruger Redhawk :  .38 Spc.",
        "Ruger Redhawk : .44 Mag.",
        "Ruger Redhawk : .44 Spc.",
        "S&W 12 :  .38 Spc.",
        "Colt Cobra :  .38 Spc.",
        "S&W 29 : .44 Mag.",
        "S&W 29 : .44 Spc.",
        "Colt Python : .357 Mag.",
        "Colt Python :  .38 Spc.",
        "Manurhin MR-73 : .357 Mag.",
        "Manurhin MR-73 :  .38 Spc.",
        "Korth Kombat : .357 Mag.",
        "Korth Kombat :  .38 Spc.",
        ""});
        this.comboBox1.Location = new System.Drawing.Point(259, 195);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(328, 21);
        this.comboBox1.TabIndex = 0;
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(713, 415);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(75, 23);
        this.button1.TabIndex = 2;
        this.button1.Text = "Continue";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // Revolvers
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Controls.Add(this.comboBox1);
        this.Name = "Revolvers";
        this.Text = "Revolvers";
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.Button button1;
}
}
 
```

using System;
using System.Drawing;
using System.Windows.Forms;
 
namespace CustWeaps
{
    public partial class BaseWeapon : Form
    {
        public BaseWeapon()
        {
            InitializeComponent();
        }
 
        public void WeaponChoice_Click(object sender, EventArgs e)
        {
            contextMenuStrip1.Show(WeaponChoice, new Point(0, WeaponChoice.Height));
            
 
        }
 
 
        public void Load_Click(object sender, EventArgs e)
        {
 
 
            Hide();
            Form6 form6 = new Form6();
            form6.Show();
 
        }
 
        public void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
        {
 
        }
 
        public void assualtRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            AssualtRifles assualtRifles = new AssualtRifles();
            assualtRifles.Show();
        }
 
 
        public void battleRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            BattleRifles battleRifles = new BattleRifles();
            battleRifles.Show();
        }
 
        public void sMGsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            SMGs sMGs = new SMGs();
            sMGs.Show();
        }
 
        public void lMGsGPMGsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            LMGs lMGs = new LMGs();
            lMGs.Show();
        }
 
        public void shotgunsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            Shotguns shotguns = new Shotguns();
            shotguns.Show();
        }
 
        public void sniperRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            SniperRifles sniperRifles = new SniperRifles();
            sniperRifles.Show();
        }
    }
}
 
``` 
 
namespace CustWeaps { partial class BaseWeapon { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.components = new System.ComponentModel.Container();
        this.WeaponChoice = new System.Windows.Forms.Button();
        this.Load = new System.Windows.Forms.Button();
        this.contextMenuStrip1 = new System.Windows.Forms.ContextMenuStrip(this.components);
        this.assualtRiflesToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.battleRiflesToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.sMGsToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
        this.lMGsGPMGsToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.shotgunsToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.sniperRiflesToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.contextMenuStrip1.SuspendLayout();
        this.SuspendLayout();
        // 
        // WeaponChoice
        // 
        this.WeaponChoice.Location = new System.Drawing.Point(344, 179);
        this.WeaponChoice.Name = "WeaponChoice";
        this.WeaponChoice.Size = new System.Drawing.Size(121, 23);
        this.WeaponChoice.TabIndex = 0;
        this.WeaponChoice.Text = "WeaponChoice";
        this.WeaponChoice.UseVisualStyleBackColor = true;
        this.WeaponChoice.Click += new System.EventHandler(this.WeaponChoice_Click);
        // 
        // Load
        // 
        this.Load.Location = new System.Drawing.Point(0, 424);
        this.Load.Name = "Load";
        this.Load.Size = new System.Drawing.Size(75, 23);
        this.Load.TabIndex = 2;
        this.Load.Text = "Load";
        this.Load.UseVisualStyleBackColor = true;
        this.Load.Click += new System.EventHandler(this.Load_Click);
        // 
        // contextMenuStrip1
        // 
        this.contextMenuStrip1.ImageScalingSize = new System.Drawing.Size(40, 40);
        this.contextMenuStrip1.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
        this.assualtRiflesToolStripMenuItem,
        this.battleRiflesToolStripMenuItem,
        this.sMGsToolStripMenuItem1,
        this.lMGsGPMGsToolStripMenuItem,
        this.shotgunsToolStripMenuItem,
        this.sniperRiflesToolStripMenuItem});
        this.contextMenuStrip1.Name = "contextMenuStrip1";
        this.contextMenuStrip1.Size = new System.Drawing.Size(181, 158);
        // 
        // assualtRiflesToolStripMenuItem
        // 
        this.assualtRiflesToolStripMenuItem.Name = "assualtRiflesToolStripMenuItem";
        this.assualtRiflesToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.assualtRiflesToolStripMenuItem.Text = "Assualt Rifles";
        this.assualtRiflesToolStripMenuItem.Click += new System.EventHandler(this.assualtRiflesToolStripMenuItem_Click);
        // 
        // battleRiflesToolStripMenuItem
        // 
        this.battleRiflesToolStripMenuItem.Name = "battleRiflesToolStripMenuItem";
        this.battleRiflesToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.battleRiflesToolStripMenuItem.Text = "Battle Rifles";
        this.battleRiflesToolStripMenuItem.Click += new System.EventHandler(this.battleRiflesToolStripMenuItem_Click);
        // 
        // sMGsToolStripMenuItem1
        // 
        this.sMGsToolStripMenuItem1.Name = "sMGsToolStripMenuItem1";
        this.sMGsToolStripMenuItem1.Size = new System.Drawing.Size(180, 22);
        this.sMGsToolStripMenuItem1.Text = "SMGs";
        this.sMGsToolStripMenuItem1.Click += new System.EventHandler(this.sMGsToolStripMenuItem_Click);
        // 
        // lMGsGPMGsToolStripMenuItem
        // 
        this.lMGsGPMGsToolStripMenuItem.Name = "lMGsGPMGsToolStripMenuItem";
        this.lMGsGPMGsToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.lMGsGPMGsToolStripMenuItem.Text = "LMGs/GPMGs";
        this.lMGsGPMGsToolStripMenuItem.Click += new System.EventHandler(this.lMGsGPMGsToolStripMenuItem_Click);
        // 
        // shotgunsToolStripMenuItem
        // 
        this.shotgunsToolStripMenuItem.Name = "shotgunsToolStripMenuItem";
        this.shotgunsToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.shotgunsToolStripMenuItem.Text = "Shotguns";
        this.shotgunsToolStripMenuItem.Click += new System.EventHandler(this.shotgunsToolStripMenuItem_Click);
        // 
        // sniperRiflesToolStripMenuItem
        // 
        this.sniperRiflesToolStripMenuItem.Name = "sniperRiflesToolStripMenuItem";
        this.sniperRiflesToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.sniperRiflesToolStripMenuItem.Text = "Sniper Rifles";
        this.sniperRiflesToolStripMenuItem.Click += new System.EventHandler(this.sniperRiflesToolStripMenuItem_Click);
        // 
        // BaseWeapon
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 453);
        this.Controls.Add(this.Load);
        this.Controls.Add(this.WeaponChoice);
        this.Name = "BaseWeapon";
        this.Text = "BaseWeapon";
        this.contextMenuStrip1.ResumeLayout(false);
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.Button WeaponChoice;
    private System.Windows.Forms.Button Load;
    private System.Windows.Forms.ContextMenuStrip contextMenuStrip1;
    private System.Windows.Forms.ToolStripMenuItem assualtRiflesToolStripMenuItem;
    private System.Windows.Forms.ToolStripMenuItem battleRiflesToolStripMenuItem;
    private System.Windows.Forms.ToolStripMenuItem sMGsToolStripMenuItem1;
    private System.Windows.Forms.ToolStripMenuItem lMGsGPMGsToolStripMenuItem;
    private System.Windows.Forms.ToolStripMenuItem shotgunsToolStripMenuItem;
    private System.Windows.Forms.ToolStripMenuItem sniperRiflesToolStripMenuItem;
}
}
 
```

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class Form2 : Form
    {
 
        public static string SetValueForRifle = "";
        public static string SetValueForRifle2 = "";
        public static string SetValueForRifle3 = "";
        public static string SetValueForRifle4 = "";
        public static string SetValueForRifle5 = "";
 
 
        public Form2()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
            int index5 = comboBox5.FindString(comboBox5.Text);
            comboBox5.SelectedIndex = comboBox5.FindStringExact("comboBox5");
            comboBox5.SelectedIndex = index5;
 
 
            SetValueForRifle5 = comboBox5.Text;
 
 
 
 
        }
 
 
        public void Continue_Click(object sender, EventArgs e)
        {
            
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
            int index5 = comboBox5.FindString(comboBox5.Text);
            comboBox5.SelectedIndex = comboBox5.FindStringExact("comboBox5");
            comboBox5.SelectedIndex = index5;
 
 
            SetValueForRifle5 = comboBox5.Text;
 
            Hide();
            Form4 form4 = new Form4();
            form4.Show();
 
        }
 
 
    }
}
 
```
 
namespace CustWeaps { partial class Form2 { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.Continue = new System.Windows.Forms.Button();
        this.label2 = new System.Windows.Forms.Label();
        this.label3 = new System.Windows.Forms.Label();
        this.label4 = new System.Windows.Forms.Label();
        this.label5 = new System.Windows.Forms.Label();
        this.label6 = new System.Windows.Forms.Label();
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.comboBox2 = new System.Windows.Forms.ComboBox();
        this.comboBox3 = new System.Windows.Forms.ComboBox();
        this.comboBox4 = new System.Windows.Forms.ComboBox();
        this.comboBox5 = new System.Windows.Forms.ComboBox();
        this.SuspendLayout();
        // 
        // Continue
        // 
        this.Continue.Location = new System.Drawing.Point(724, 424);
        this.Continue.Name = "Continue";
        this.Continue.Size = new System.Drawing.Size(75, 23);
        this.Continue.TabIndex = 10;
        this.Continue.Text = "Continue";
        this.Continue.UseVisualStyleBackColor = true;
        this.Continue.Click += new System.EventHandler(this.Continue_Click);
        // 
        // label2
        // 
        this.label2.AutoSize = true;
        this.label2.Location = new System.Drawing.Point(403, 86);
        this.label2.Name = "label2";
        this.label2.Size = new System.Drawing.Size(56, 13);
        this.label2.TabIndex = 12;
        this.label2.Text = "Top Piece";
        // 
        // label3
        // 
        this.label3.AutoSize = true;
        this.label3.Location = new System.Drawing.Point(403, 119);
        this.label3.Name = "label3";
        this.label3.Size = new System.Drawing.Size(44, 13);
        this.label3.TabIndex = 13;
        this.label3.Text = "Reciver";
        // 
        // label4
        // 
        this.label4.AutoSize = true;
        this.label4.Location = new System.Drawing.Point(403, 151);
        this.label4.Name = "label4";
        this.label4.Size = new System.Drawing.Size(34, 13);
        this.label4.TabIndex = 14;
        this.label4.Text = "Barrel";
        // 
        // label5
        // 
        this.label5.AutoSize = true;
        this.label5.Location = new System.Drawing.Point(403, 186);
        this.label5.Name = "label5";
        this.label5.Size = new System.Drawing.Size(35, 13);
        this.label5.TabIndex = 15;
        this.label5.Text = "Stock";
        // 
        // label6
        // 
        this.label6.AutoSize = true;
        this.label6.Location = new System.Drawing.Point(403, 213);
        this.label6.Name = "label6";
        this.label6.Size = new System.Drawing.Size(60, 13);
        this.label6.TabIndex = 16;
        this.label6.Text = "Handguard";
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "Standard\n",
        "Railed\n",
        "Flattop\n",
        "Railed Flattop\n",
        "Scope Rings\n",
        "Scope Rings Flattop\n"});
        this.comboBox1.Location = new System.Drawing.Point(465, 86);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(210, 21);
        this.comboBox1.TabIndex = 17;
        // 
        // comboBox2
        // 
        this.comboBox2.FormattingEnabled = true;
        this.comboBox2.Items.AddRange(new object[] {
        "Standard\n",
        "Lightweight\n",
        "Heavy Duty\n"});
        this.comboBox2.Location = new System.Drawing.Point(465, 116);
        this.comboBox2.Name = "comboBox2";
        this.comboBox2.Size = new System.Drawing.Size(210, 21);
        this.comboBox2.TabIndex = 18;
        // 
        // comboBox3
        // 
        this.comboBox3.FormattingEnabled = true;
        this.comboBox3.Items.AddRange(new object[] {
        "Standard - Bare Muzzle\n",
        "Light - Bare Muzzle\n",
        "Heavy - Bare Muzzle\n",
        "Standard -Threaded\n",
        "Light -Threaded\n",
        "Heavy -Threaded\n",
        "Standard - Flash Hider\n",
        "Light - Flash Hider\n",
        "Heavy - Flash Hider\n",
        "Elongated Standard - Bare Muzzle\n",
        "Elongated Light - Bare Muzzle\n",
        "Elongated Heavy - Bare Muzzle\n",
        "Elongated Standard -Threaded\n",
        "Elongated Light -Threaded\n",
        "Elongated Heavy -Threaded\n",
        "Elongated Standard - Flash Hider\n",
        "Elongated Light - Flash Hider\n",
        "Elongated Heavy - Flash Hider\n",
        "Sawn-off Standard - Bare Muzzle\n",
        "Sawn-off Light - Bare Muzzle\n",
        "Sawn-off Heavy - Bare Muzzle\n",
        "Sawn-off Standard - Threaded\n",
        "Sawn-off Light - Threaded\n",
        "Sawn-off Heavy - Threaded\n",
        "Sawn-off Standard - Flash Hider\n",
        "Sawn-off Light - Flash Hider\n",
        "Sawn-off Heavy - Flash Hider\n"});
        this.comboBox3.Location = new System.Drawing.Point(465, 143);
        this.comboBox3.Name = "comboBox3";
        this.comboBox3.Size = new System.Drawing.Size(210, 21);
        this.comboBox3.TabIndex = 19;
        // 
        // comboBox4
        // 
        this.comboBox4.FormattingEnabled = true;
        this.comboBox4.Items.AddRange(new object[] {
        "Standard\n",
        "Synthetic\n",
        "Wood\n",
        "Wire Underfolding\n",
        "Synthetic Sidefolding\n",
        "Wire Sidefolding\n",
        "Synthetic Telescopic\n",
        "Wire Telescopic\n",
        "None\n"});
        this.comboBox4.Location = new System.Drawing.Point(465, 183);
        this.comboBox4.Name = "comboBox4";
        this.comboBox4.Size = new System.Drawing.Size(210, 21);
        this.comboBox4.TabIndex = 20;
        // 
        // comboBox5
        // 
        this.comboBox5.FormattingEnabled = true;
        this.comboBox5.Items.AddRange(new object[] {
        "Standard\n",
        "Long\n",
        "Short\n",
        "Standard - Railed\n",
        "Long - Railed\n",
        "Short - Railed\n",
        "Standard - Grip\n",
        "Long - Grip\n",
        "Short - Grip\n",
        "Standard - Railed Grip\n",
        "Long - Railed Grip\n"});
        this.comboBox5.Location = new System.Drawing.Point(465, 210);
        this.comboBox5.Name = "comboBox5";
        this.comboBox5.Size = new System.Drawing.Size(210, 21);
        this.comboBox5.TabIndex = 21;
        // 
        // Form2
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.comboBox5);
        this.Controls.Add(this.comboBox4);
        this.Controls.Add(this.comboBox3);
        this.Controls.Add(this.comboBox2);
        this.Controls.Add(this.comboBox1);
        this.Controls.Add(this.label6);
        this.Controls.Add(this.label5);
        this.Controls.Add(this.label4);
        this.Controls.Add(this.label3);
        this.Controls.Add(this.label2);
        this.Controls.Add(this.Continue);
        this.Name = "Form2";
        this.Text = "Weapon Mod";
        this.ResumeLayout(false);
        this.PerformLayout();
 
    }
 
    #endregion
    private System.Windows.Forms.Button Continue;
    private System.Windows.Forms.Label label2;
    private System.Windows.Forms.Label label3;
    private System.Windows.Forms.Label label4;
    private System.Windows.Forms.Label label5;
    private System.Windows.Forms.Label label6;
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.ComboBox comboBox2;
    private System.Windows.Forms.ComboBox comboBox3;
    private System.Windows.Forms.ComboBox comboBox4;
    private System.Windows.Forms.ComboBox comboBox5;
}
}
 
```

using System;
using System.Drawing;
using System.Windows.Forms;
 
namespace CustWeaps
{
    public partial class Form3 : Form
    {
        public Form3()
        {
            InitializeComponent();
        }
 
        private void button1_Click(object sender, EventArgs e)
        {
            contextMenuStrip1.Show(button1, new Point(0, button1.Height));
 
        }
 
        private void automaticToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            Automatics automatics = new Automatics();
            automatics.Show();
        }
 
        private void revolversToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            Revolvers revolvers = new Revolvers();
            revolvers.Show();
        }
    }
}
 
```

namespace CustWeaps { partial class Form3 { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.components = new System.ComponentModel.Container();
        this.button1 = new System.Windows.Forms.Button();
        this.contextMenuStrip1 = new System.Windows.Forms.ContextMenuStrip(this.components);
        this.automaticToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.revolversToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
        this.contextMenuStrip1.SuspendLayout();
        this.SuspendLayout();
        // 
        // button1
        // 
        this.button1.Location = new System.Drawing.Point(343, 163);
        this.button1.Name = "button1";
        this.button1.Size = new System.Drawing.Size(148, 23);
        this.button1.TabIndex = 0;
        this.button1.Text = "Sidearm Choice";
        this.button1.UseVisualStyleBackColor = true;
        this.button1.Click += new System.EventHandler(this.button1_Click);
        // 
        // contextMenuStrip1
        // 
        this.contextMenuStrip1.ImageScalingSize = new System.Drawing.Size(40, 40);
        this.contextMenuStrip1.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
        this.automaticToolStripMenuItem,
        this.revolversToolStripMenuItem});
        this.contextMenuStrip1.Name = "contextMenuStrip1";
        this.contextMenuStrip1.Size = new System.Drawing.Size(136, 48);
        // 
        // automaticToolStripMenuItem
        // 
        this.automaticToolStripMenuItem.Name = "automaticToolStripMenuItem";
        this.automaticToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.automaticToolStripMenuItem.Text = "Automatics";
        this.automaticToolStripMenuItem.Click += new System.EventHandler(this.automaticToolStripMenuItem_Click);
        // 
        // revolversToolStripMenuItem
        // 
        this.revolversToolStripMenuItem.Name = "revolversToolStripMenuItem";
        this.revolversToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
        this.revolversToolStripMenuItem.Text = "Revolvers";
        this.revolversToolStripMenuItem.Click += new System.EventHandler(this.revolversToolStripMenuItem_Click);
        // 
        // Form3
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.button1);
        this.Name = "Form3";
        this.Text = "Base Sidearm";
        this.contextMenuStrip1.ResumeLayout(false);
        this.ResumeLayout(false);
 
    }
 
    #endregion
 
    private System.Windows.Forms.Button button1;
    private System.Windows.Forms.ContextMenuStrip contextMenuStrip1;
    private System.Windows.Forms.ToolStripMenuItem automaticToolStripMenuItem;
    private System.Windows.Forms.ToolStripMenuItem revolversToolStripMenuItem;
}
}
 
```
 
using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class Form4 : Form
    {
 
        public static string SetValueForRifle = "";
        public static string SetValueForRifle2 = "";
        public static string SetValueForRifle3 = "";
        public static string SetValueForRifle4 = "";
 
 
        public Form4()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
 
        }
 
 
        public void Continue_Click(object sender, EventArgs e)
        {
 
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
 
            Hide();
            Sidearms sidearms = new Sidearms();
            sidearms.Show();
        }
 
 
    }
}
 
```
 
namespace CustWeaps { partial class Form4 { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.Continue = new System.Windows.Forms.Button();
        this.label1 = new System.Windows.Forms.Label();
        this.label2 = new System.Windows.Forms.Label();
        this.label3 = new System.Windows.Forms.Label();
        this.label4 = new System.Windows.Forms.Label();
        this.comboBox1 = new System.Windows.Forms.ComboBox();
        this.comboBox2 = new System.Windows.Forms.ComboBox();
        this.comboBox3 = new System.Windows.Forms.ComboBox();
        this.comboBox4 = new System.Windows.Forms.ComboBox();
        this.SuspendLayout();
        // 
        // Continue
        // 
        this.Continue.Location = new System.Drawing.Point(713, 415);
        this.Continue.Name = "Continue";
        this.Continue.Size = new System.Drawing.Size(75, 23);
        this.Continue.TabIndex = 4;
        this.Continue.Text = "Continue";
        this.Continue.UseVisualStyleBackColor = true;
        this.Continue.Click += new System.EventHandler(this.Continue_Click);
        // 
        // label1
        // 
        this.label1.AutoSize = true;
        this.label1.Location = new System.Drawing.Point(357, 44);
        this.label1.Name = "label1";
        this.label1.Size = new System.Drawing.Size(32, 13);
        this.label1.TabIndex = 5;
        this.label1.Text = "Optic";
        // 
        // label2
        // 
        this.label2.AutoSize = true;
        this.label2.Location = new System.Drawing.Point(357, 67);
        this.label2.Name = "label2";
        this.label2.Size = new System.Drawing.Size(62, 13);
        this.label2.TabIndex = 6;
        this.label2.Text = "Underbarrel";
        // 
        // label3
        // 
        this.label3.AutoSize = true;
        this.label3.Location = new System.Drawing.Point(357, 96);
        this.label3.Name = "label3";
        this.label3.Size = new System.Drawing.Size(49, 13);
        this.label3.TabIndex = 7;
        this.label3.Text = "Side Rail";
        // 
        // label4
        // 
        this.label4.AutoSize = true;
        this.label4.Location = new System.Drawing.Point(357, 123);
        this.label4.Name = "label4";
        this.label4.Size = new System.Drawing.Size(40, 13);
        this.label4.TabIndex = 8;
        this.label4.Text = "Muzzle";
        // 
        // comboBox1
        // 
        this.comboBox1.FormattingEnabled = true;
        this.comboBox1.Items.AddRange(new object[] {
        "None\n",
        "1-4x\n",
        "1-6x\n",
        "1-8x\n",
        "1-10x\n",
        "1-12x\n",
        "2-10x\n",
        "2-15x\n",
        "2-25x\n",
        "3-7x\n",
        "3-9x\n",
        "3-14x\n",
        "3-18x\n",
        "3-23x\n",
        "3-25x\n",
        "3-27x\n",
        "3-36x\n",
        "5-10x\n",
        "5-20x\n",
        "5-30x\n",
        "10-36x\n",
        "10-40x\n",
        "10-42x\n",
        "10-45x\n",
        "10-46x\n",
        "10-48x\n",
        "10-50x\n",
        "10-52x\n",
        "10-55x\n",
        "10-56x\n",
        "25-56x\n",
        "25-58x\n",
        "Red Dot 1-3x\n"});
        this.comboBox1.Location = new System.Drawing.Point(443, 36);
        this.comboBox1.Name = "comboBox1";
        this.comboBox1.Size = new System.Drawing.Size(215, 21);
        this.comboBox1.TabIndex = 9;
        // 
        // comboBox2
        // 
        this.comboBox2.FormattingEnabled = true;
        this.comboBox2.Items.AddRange(new object[] {
        "None\n",
        "Vertical Foregrip\n",
        "Horizontal Foregrip\n",
        "AR-15 Pistol Grip\n",
        "M203 : 40mm\n",
        "H&K 79 : 40mm\n",
        "XM148 : 40mm\n",
        "GP-25 : 40mm Caseless\n",
        "Flashlight\n",
        "Mossberg 500 : 12 Gauge\n",
        "Remington 870 : 12 Gauge\n",
        "Bayonet\n",
        "Bi-Pod\n"});
        this.comboBox2.Location = new System.Drawing.Point(443, 64);
        this.comboBox2.Name = "comboBox2";
        this.comboBox2.Size = new System.Drawing.Size(215, 21);
        this.comboBox2.TabIndex = 10;
        // 
        // comboBox3
        // 
        this.comboBox3.FormattingEnabled = true;
        this.comboBox3.Items.AddRange(new object[] {
        "None\n",
        "Flashlight\n",
        "Laser\n",
        "Carry Handel\n",
        "Top Rail Mount\n"});
        this.comboBox3.Location = new System.Drawing.Point(443, 93);
        this.comboBox3.Name = "comboBox3";
        this.comboBox3.Size = new System.Drawing.Size(215, 21);
        this.comboBox3.TabIndex = 11;
        // 
        // comboBox4
        // 
        this.comboBox4.FormattingEnabled = true;
        this.comboBox4.Items.AddRange(new object[] {
        "None\n",
        "Suppressor\n",
        "Compensator\n",
        "Muzzle Break\n",
        "Rifle Gernade Break - 22mm Spigot\n"});
        this.comboBox4.Location = new System.Drawing.Point(443, 120);
        this.comboBox4.Name = "comboBox4";
        this.comboBox4.Size = new System.Drawing.Size(215, 21);
        this.comboBox4.TabIndex = 12;
        // 
        // Form4
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.comboBox4);
        this.Controls.Add(this.comboBox3);
        this.Controls.Add(this.comboBox2);
        this.Controls.Add(this.comboBox1);
        this.Controls.Add(this.label4);
        this.Controls.Add(this.label3);
        this.Controls.Add(this.label2);
        this.Controls.Add(this.label1);
        this.Controls.Add(this.Continue);
        this.Name = "Form4";
        this.Text = "Weapon Attachment";
        this.ResumeLayout(false);
        this.PerformLayout();
 
    }
 
    #endregion
    private System.Windows.Forms.Button Continue;
    private System.Windows.Forms.Label label1;
    private System.Windows.Forms.Label label2;
    private System.Windows.Forms.Label label3;
    private System.Windows.Forms.Label label4;
    private System.Windows.Forms.ComboBox comboBox1;
    private System.Windows.Forms.ComboBox comboBox2;
    private System.Windows.Forms.ComboBox comboBox3;
    private System.Windows.Forms.ComboBox comboBox4;
}
}
 
``` 
 
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.IO;
using Newtonsoft.Json;
 
 
 
namespace CustWeaps
{
    public partial class Form5 : Form
    {
        public Form5()
        {
            InitializeComponent();
            label1.Text = AssualtRifles.SetValueForRifle;
            label1.AutoSize = true;
            label11.Text = BattleRifles.SetValueForRifle;
            label11.AutoSize = true;
            label12.Text = SMGs.SetValueForRifle;
            label12.AutoSize = true;
            label13.Text = LMGs.SetValueForRifle;
            label13.AutoSize = true;
            label14.Text = Shotguns.SetValueForRifle;
            label14.AutoSize = true;
            label15.Text = SniperRifles.SetValueForRifle;
            label15.AutoSize = true;
 
 
 
            label2.Text = Form2.SetValueForRifle;
            label2.AutoSize = true;
            label3.Text = Form2.SetValueForRifle2;
            label3.AutoSize = true;
            label4.Text = Form2.SetValueForRifle3;
            label4.AutoSize = true;
            label5.Text = Form2.SetValueForRifle4;
            label5.AutoSize = true;
            label6.Text = Form2.SetValueForRifle5;
            label6.AutoSize = true;
 
            label7.Text = Form4.SetValueForRifle;
            label7.AutoSize = true;
            label8.Text = Form4.SetValueForRifle2;
            label8.AutoSize = true;
            label9.Text = Form4.SetValueForRifle3;
            label9.AutoSize = true;
            label10.Text = Form4.SetValueForRifle4;
            label10.AutoSize = true;
 
 
 
 
 
 
            label17.Text = Automatics.SetValueForRifle;
            label17.AutoSize = true;
            label18.Text = Revolvers.SetValueForRifle;
            label18.AutoSize = true;
 
 
            label19.Text = sideArmMods.SetValueForRifle;
            label19.AutoSize = true;
            label20.Text = sideArmMods.SetValueForRifle2;
            label20.AutoSize = true;
            label21.Text = sideArmMods.SetValueForRifle3;
            label21.AutoSize = true;
            label22.Text = sideArmMods.SetValueForRifle4;
            label22.AutoSize = true;
 
 
            label23.Text = sideArmAttachments.SetValueForRifle;
            label23.AutoSize = true;
            label24.Text = sideArmAttachments.SetValueForRifle2;
            label24.AutoSize = true;
 
 
        }
 
        public void Finish_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }
 
        public void Save_Click(object sender, EventArgs e)
        {
            List<UserData> _data = new List<UserData>();
            _data.Add(new UserData()
            {
                AssualtRifle = AssualtRifles.SetValueForRifle,
 
                BattleRifle = BattleRifles.SetValueForRifle,
 
                Submachine_Gun = SMGs.SetValueForRifle,
 
                Light_or_General_Purpose_Machine_Gun = LMGs.SetValueForRifle,
 
                Shotgun = Shotguns.SetValueForRifle,
 
                SniperRifle = SniperRifles.SetValueForRifle,
 
 
                TopPiece = Form2.SetValueForRifle,
 
                Reciver = Form2.SetValueForRifle2,
 
                Barrel = Form2.SetValueForRifle3,
 
                Stock = Form2.SetValueForRifle4,
 
                Handguard = Form2.SetValueForRifle5,
 
 
                Optic = Form4.SetValueForRifle,
 
                Underbarrel = Form4.SetValueForRifle2,
 
                SideRails = Form4.SetValueForRifle3,
 
                Muzzle = Form4.SetValueForRifle4,
 
 
 
 
                Automatic = Automatics.SetValueForRifle,
 
                Revolver = Revolvers.SetValueForRifle,
 
                Pistol_Barrel = sideArmMods.SetValueForRifle,
 
                Trigger = sideArmMods.SetValueForRifle2,
 
                Slide = sideArmMods.SetValueForRifle3,
 
                Frame = sideArmMods.SetValueForRifle4,
 
                Pistol_Muzzle = sideArmAttachments.SetValueForRifle,
 
                RailMount = sideArmAttachments.SetValueForRifle2
 
 
 
 
 
 
 
            });
 
 
            string json = JsonConvert.SerializeObject(_data.ToArray());
 
            
 
            File.WriteAllText("CustomGun.json", json);
            
 
        }
        public class UserData
        {
            public string AssualtRifle
            {
                get;
                set;
            }
 
            public string BattleRifle
            {
                get;
                set;
            }
 
            public string Submachine_Gun
            {
                get;
                set;
            }
 
            public string Light_or_General_Purpose_Machine_Gun
            {
                get;
                set;
            }
 
            public string Shotgun
            {
                get;
                set;
            }
 
            public string SniperRifle
            {
                get;
                set;
            }
 
 
 
 
 
            public string TopPiece
            {
                get;
                set;
            }
 
            public string Reciver
            {
                get;
                set;
            }
 
            public string Barrel
            {
                get;
                set;
            }
 
            public string Stock
            {
                get;
                set;
            }
 
            public string Handguard
            {
                get;
                set;
            }
 
 
 
 
            public string Optic
            {
                get;
                set;
            }
 
            public string Underbarrel
            {
                get;
                set;
            }
 
            public string SideRails
            {
                get;
                set;
            }
 
            public string Muzzle
            {
                get;
                set;
            }
 
 
 
 
            public string Automatic
            {
                get;
                set;
            }
 
            public string Revolver
            {
                get;
                set;
            }
 
 
 
 
            public string Pistol_Barrel
            {
                get;
                set;
            }
 
            public string Trigger
            {
                get;
                set;
            }
 
            public string Slide
            {
                get;
                set;
            }
 
            public string Frame
            {
                get;
                set;
            }
 
 
 
            public string Pistol_Muzzle
            {
                get;
                set;
            }
 
            public string RailMount
            {
                get;
                set;
            }
 
        }
 
    }
 
}
 
``` 
 
namespace CustWeaps { partial class Form5 { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.Finish = new System.Windows.Forms.Button();
        this.Save = new System.Windows.Forms.Button();
        this.label2 = new System.Windows.Forms.Label();
        this.label3 = new System.Windows.Forms.Label();
        this.label4 = new System.Windows.Forms.Label();
        this.label5 = new System.Windows.Forms.Label();
        this.label6 = new System.Windows.Forms.Label();
        this.label7 = new System.Windows.Forms.Label();
        this.label8 = new System.Windows.Forms.Label();
        this.label9 = new System.Windows.Forms.Label();
        this.label10 = new System.Windows.Forms.Label();
        this.label17 = new System.Windows.Forms.Label();
        this.label18 = new System.Windows.Forms.Label();
        this.label19 = new System.Windows.Forms.Label();
        this.label20 = new System.Windows.Forms.Label();
        this.label21 = new System.Windows.Forms.Label();
        this.label22 = new System.Windows.Forms.Label();
        this.label23 = new System.Windows.Forms.Label();
        this.label24 = new System.Windows.Forms.Label();
        this.label1 = new System.Windows.Forms.Label();
        this.label11 = new System.Windows.Forms.Label();
        this.label12 = new System.Windows.Forms.Label();
        this.label13 = new System.Windows.Forms.Label();
        this.label14 = new System.Windows.Forms.Label();
        this.label15 = new System.Windows.Forms.Label();
        this.SuspendLayout();
        // 
        // Finish
        // 
        this.Finish.Location = new System.Drawing.Point(713, 415);
        this.Finish.Name = "Finish";
        this.Finish.Size = new System.Drawing.Size(75, 23);
        this.Finish.TabIndex = 1;
        this.Finish.Text = "Finish";
        this.Finish.UseVisualStyleBackColor = true;
        this.Finish.Click += new System.EventHandler(this.Finish_Click);
        // 
        // Save
        // 
        this.Save.Location = new System.Drawing.Point(12, 415);
        this.Save.Name = "Save";
        this.Save.Size = new System.Drawing.Size(75, 23);
        this.Save.TabIndex = 2;
        this.Save.Text = "Save";
        this.Save.UseVisualStyleBackColor = true;
        this.Save.Click += new System.EventHandler(this.Save_Click);
        // 
        // label2
        // 
        this.label2.AutoSize = true;
        this.label2.Location = new System.Drawing.Point(305, 156);
        this.label2.Name = "label2";
        this.label2.Size = new System.Drawing.Size(35, 13);
        this.label2.TabIndex = 4;
        this.label2.Text = "label2";
        // 
        // label3
        // 
        this.label3.AutoSize = true;
        this.label3.Location = new System.Drawing.Point(305, 169);
        this.label3.Name = "label3";
        this.label3.Size = new System.Drawing.Size(35, 13);
        this.label3.TabIndex = 5;
        this.label3.Text = "label3";
        // 
        // label4
        // 
        this.label4.AutoSize = true;
        this.label4.Location = new System.Drawing.Point(305, 182);
        this.label4.Name = "label4";
        this.label4.Size = new System.Drawing.Size(35, 13);
        this.label4.TabIndex = 6;
        this.label4.Text = "label4";
        // 
        // label5
        // 
        this.label5.AutoSize = true;
        this.label5.Location = new System.Drawing.Point(305, 195);
        this.label5.Name = "label5";
        this.label5.Size = new System.Drawing.Size(35, 13);
        this.label5.TabIndex = 7;
        this.label5.Text = "label5";
        // 
        // label6
        // 
        this.label6.AutoSize = true;
        this.label6.Location = new System.Drawing.Point(305, 208);
        this.label6.Name = "label6";
        this.label6.Size = new System.Drawing.Size(35, 13);
        this.label6.TabIndex = 8;
        this.label6.Text = "label6";
        // 
        // label7
        // 
        this.label7.AutoSize = true;
        this.label7.Location = new System.Drawing.Point(305, 231);
        this.label7.Name = "label7";
        this.label7.Size = new System.Drawing.Size(35, 13);
        this.label7.TabIndex = 9;
        this.label7.Text = "label7";
        // 
        // label8
        // 
        this.label8.AutoSize = true;
        this.label8.Location = new System.Drawing.Point(305, 244);
        this.label8.Name = "label8";
        this.label8.Size = new System.Drawing.Size(35, 13);
        this.label8.TabIndex = 10;
        this.label8.Text = "label8";
        // 
        // label9
        // 
        this.label9.AutoSize = true;
        this.label9.Location = new System.Drawing.Point(305, 257);
        this.label9.Name = "label9";
        this.label9.Size = new System.Drawing.Size(35, 13);
        this.label9.TabIndex = 11;
        this.label9.Text = "label9";
        // 
        // label10
        // 
        this.label10.AutoSize = true;
        this.label10.Location = new System.Drawing.Point(305, 270);
        this.label10.Name = "label10";
        this.label10.Size = new System.Drawing.Size(41, 13);
        this.label10.TabIndex = 12;
        this.label10.Text = "label10";
        // 
        // label17
        // 
        this.label17.AutoSize = true;
        this.label17.Location = new System.Drawing.Point(595, 120);
        this.label17.Name = "label17";
        this.label17.Size = new System.Drawing.Size(41, 13);
        this.label17.TabIndex = 19;
        this.label17.Text = "label17";
        // 
        // label18
        // 
        this.label18.AutoSize = true;
        this.label18.Location = new System.Drawing.Point(595, 107);
        this.label18.Name = "label18";
        this.label18.Size = new System.Drawing.Size(41, 13);
        this.label18.TabIndex = 20;
        this.label18.Text = "label18";
        // 
        // label19
        // 
        this.label19.AutoSize = true;
        this.label19.Location = new System.Drawing.Point(595, 156);
        this.label19.Name = "label19";
        this.label19.Size = new System.Drawing.Size(41, 13);
        this.label19.TabIndex = 21;
        this.label19.Text = "label19";
        // 
        // label20
        // 
        this.label20.AutoSize = true;
        this.label20.Location = new System.Drawing.Point(595, 169);
        this.label20.Name = "label20";
        this.label20.Size = new System.Drawing.Size(41, 13);
        this.label20.TabIndex = 22;
        this.label20.Text = "label20";
        // 
        // label21
        // 
        this.label21.AutoSize = true;
        this.label21.Location = new System.Drawing.Point(595, 182);
        this.label21.Name = "label21";
        this.label21.Size = new System.Drawing.Size(41, 13);
        this.label21.TabIndex = 23;
        this.label21.Text = "label21";
        // 
        // label22
        // 
        this.label22.AutoSize = true;
        this.label22.Location = new System.Drawing.Point(595, 195);
        this.label22.Name = "label22";
        this.label22.Size = new System.Drawing.Size(41, 13);
        this.label22.TabIndex = 24;
        this.label22.Text = "label22";
        // 
        // label23
        // 
        this.label23.AutoSize = true;
        this.label23.Location = new System.Drawing.Point(595, 218);
        this.label23.Name = "label23";
        this.label23.Size = new System.Drawing.Size(41, 13);
        this.label23.TabIndex = 25;
        this.label23.Text = "label23";
        // 
        // label24
        // 
        this.label24.AutoSize = true;
        this.label24.Location = new System.Drawing.Point(595, 231);
        this.label24.Name = "label24";
        this.label24.Size = new System.Drawing.Size(41, 13);
        this.label24.TabIndex = 26;
        this.label24.Text = "label24";
        // 
        // label1
        // 
        this.label1.AutoSize = true;
        this.label1.Location = new System.Drawing.Point(305, 68);
        this.label1.Name = "label1";
        this.label1.Size = new System.Drawing.Size(35, 13);
        this.label1.TabIndex = 27;
        this.label1.Text = "label1";
        // 
        // label11
        // 
        this.label11.AutoSize = true;
        this.label11.Location = new System.Drawing.Point(305, 81);
        this.label11.Name = "label11";
        this.label11.Size = new System.Drawing.Size(41, 13);
        this.label11.TabIndex = 28;
        this.label11.Text = "label11";
        // 
        // label12
        // 
        this.label12.AutoSize = true;
        this.label12.Location = new System.Drawing.Point(305, 94);
        this.label12.Name = "label12";
        this.label12.Size = new System.Drawing.Size(41, 13);
        this.label12.TabIndex = 29;
        this.label12.Text = "label12";
        // 
        // label13
        // 
        this.label13.AutoSize = true;
        this.label13.Location = new System.Drawing.Point(305, 107);
        this.label13.Name = "label13";
        this.label13.Size = new System.Drawing.Size(41, 13);
        this.label13.TabIndex = 30;
        this.label13.Text = "label13";
        // 
        // label14
        // 
        this.label14.AutoSize = true;
        this.label14.Location = new System.Drawing.Point(305, 120);
        this.label14.Name = "label14";
        this.label14.Size = new System.Drawing.Size(41, 13);
        this.label14.TabIndex = 31;
        this.label14.Text = "label14";
        // 
        // label15
        // 
        this.label15.AutoSize = true;
        this.label15.Location = new System.Drawing.Point(305, 134);
        this.label15.Name = "label15";
        this.label15.Size = new System.Drawing.Size(41, 13);
        this.label15.TabIndex = 32;
        this.label15.Text = "label15";
        // 
        // Form5
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.label15);
        this.Controls.Add(this.label14);
        this.Controls.Add(this.label13);
        this.Controls.Add(this.label12);
        this.Controls.Add(this.label11);
        this.Controls.Add(this.label1);
        this.Controls.Add(this.label24);
        this.Controls.Add(this.label23);
        this.Controls.Add(this.label22);
        this.Controls.Add(this.label21);
        this.Controls.Add(this.label20);
        this.Controls.Add(this.label19);
        this.Controls.Add(this.label18);
        this.Controls.Add(this.label17);
        this.Controls.Add(this.label10);
        this.Controls.Add(this.label9);
        this.Controls.Add(this.label8);
        this.Controls.Add(this.label7);
        this.Controls.Add(this.label6);
        this.Controls.Add(this.label5);
        this.Controls.Add(this.label4);
        this.Controls.Add(this.label3);
        this.Controls.Add(this.label2);
        this.Controls.Add(this.Save);
        this.Controls.Add(this.Finish);
        this.Name = "Form5";
        this.Text = "Weapon Info";
        this.ResumeLayout(false);
        this.PerformLayout();
 
    }
 
    #endregion
    private System.Windows.Forms.Button Finish;
    private System.Windows.Forms.Button Save;
    private System.Windows.Forms.Label label2;
    private System.Windows.Forms.Label label3;
    private System.Windows.Forms.Label label4;
    private System.Windows.Forms.Label label5;
    private System.Windows.Forms.Label label6;
    private System.Windows.Forms.Label label7;
    private System.Windows.Forms.Label label8;
    private System.Windows.Forms.Label label9;
    private System.Windows.Forms.Label label10;
    private System.Windows.Forms.Label label17;
    private System.Windows.Forms.Label label18;
    private System.Windows.Forms.Label label19;
    private System.Windows.Forms.Label label20;
    private System.Windows.Forms.Label label21;
    private System.Windows.Forms.Label label22;
    private System.Windows.Forms.Label label23;
    private System.Windows.Forms.Label label24;
    private System.Windows.Forms.Label label1;
    private System.Windows.Forms.Label label11;
    private System.Windows.Forms.Label label12;
    private System.Windows.Forms.Label label13;
    private System.Windows.Forms.Label label14;
    private System.Windows.Forms.Label label15;
}
}
 
``` 

using System;
using System.IO;
using System.Windows.Forms;
 
 
 
namespace CustWeaps
{
    public partial class Form6 : Form
    {
 
        
        public Form6()
        {
            InitializeComponent();
        }
 
        public void SavedGun_Click(object sender, EventArgs e)
        {
 
           textBox1.Text =  File.ReadAllText("CustomGun.json");
 
 
        }
 
 
 
 
        public class UserData
        {
            public string AssualtRifle
            {
                get;
                set;
            }
 
            public string BattleRifle
            {
                get;
                set;
            }
 
            public string Submachine_Gun
            {
                get;
                set;
            }
 
            public string Light_or_General_Purpose_Machine_Gun
            {
                get;
                set;
            }
 
            public string Shotgun
            {
                get;
                set;
            }
 
            public string SniperRifle
            {
                get;
                set;
            }
 
 
            public string TopPiece
            {
                get;
                set;
            }
 
            public string Reciver
            {
                get;
                set;
            }
 
            public string Barrel
            {
                get;
                set;
            }
 
            public string Stock
            {
                get;
                set;
            }
 
            public string Handguard
            {
                get;
                set;
            }
 
 
 
 
            public string Optic
            {
                get;
                set;
            }
 
            public string Underbarrel
            {
                get;
                set;
            }
 
            public string SideRails
            {
                get;
                set;
            }
 
            public string Muzzle
            {
                get;
                set;
            }
 
 
 
            public string Automatic
            {
                get;
                set;
            }
 
            public string Revolver
            {
                get;
                set;
            }
 
 
 
 
            public string Pistol_Barrel
            {
                get;
                set;
            }
 
            public string Trigger
            {
                get;
                set;
            }
 
            public string Slide
            {
                get;
                set;
            }
 
            public string Frame
            {
                get;
                set;
            }
 
 
 
            public string Pistol_Muzzle
            {
                get;
                set;
            }
 
            public string RailMount
            {
                get;
                set;
            }
 
        }
 
 
 
    }
}
 
``` 
 
namespace CustWeaps { partial class Form6 { ///
/// Required designer variable. ///private System.ComponentModel.IContainer components = null;
    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }
        base.Dispose(disposing);
    }
 
    #region Windows Form Designer generated code
 
    /// <summary>
    /// Required method for Designer support - do not modify
    /// the contents of this method with the code editor.
    /// </summary>
    private void InitializeComponent()
    {
        this.SavedGun = new System.Windows.Forms.Button();
        this.textBox1 = new System.Windows.Forms.TextBox();
        this.SuspendLayout();
        // 
        // SavedGun
        // 
        this.SavedGun.Location = new System.Drawing.Point(289, 12);
        this.SavedGun.Name = "SavedGun";
        this.SavedGun.Size = new System.Drawing.Size(212, 23);
        this.SavedGun.TabIndex = 0;
        this.SavedGun.Text = "Select Ptr-loaded Custom Weapon";
        this.SavedGun.UseVisualStyleBackColor = true;
        this.SavedGun.Click += new System.EventHandler(this.SavedGun_Click);
        // 
        // textBox1
        // 
        this.textBox1.Location = new System.Drawing.Point(27, 73);
        this.textBox1.Multiline = true;
        this.textBox1.Name = "textBox1";
        this.textBox1.Size = new System.Drawing.Size(751, 322);
        this.textBox1.TabIndex = 1;
        // 
        // Form6
        // 
        this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.textBox1);
        this.Controls.Add(this.SavedGun);
        this.Name = "Form6";
        this.Text = "Load Weapon";
        this.ResumeLayout(false);
        this.PerformLayout();
 
    }
 
    #endregion
 
    private System.Windows.Forms.Button SavedGun;
    private System.Windows.Forms.TextBox textBox1;
}
}
 
``` 

using System;
using System.Windows.Forms;
 
namespace CustWeaps
{
 
    public partial class sideArmMods : Form
    {
 
        public static string SetValueForRifle = "";
        public static string SetValueForRifle2 = "";
        public static string SetValueForRifle3 = "";
        public static string SetValueForRifle4 = "";
 
 
        public sideArmMods()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
 
        }
 
 
        private void button1_Click(object sender, EventArgs e)
        {
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
            comboBox1.SelectedIndex = index;
 
 
            SetValueForRifle = comboBox1.Text;
 
            int index2 = comboBox2.FindString(comboBox2.Text);
            comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
            comboBox2.SelectedIndex = index2;
 
 
            SetValueForRifle2 = comboBox2.Text;
 
            int index3 = comboBox3.FindString(comboBox3.Text);
            comboBox3.SelectedIndex = comboBox3.FindStringExact("comboBox3");
            comboBox3.SelectedIndex = index3;
 
 
            SetValueForRifle3 = comboBox3.Text;
 
            int index4 = comboBox4.FindString(comboBox4.Text);
            comboBox4.SelectedIndex = comboBox4.FindStringExact("comboBox4");
            comboBox4.SelectedIndex = index4;
 
 
            SetValueForRifle4 = comboBox4.Text;
 
 
            Hide();
            sideArmAttachments armAttachments = new sideArmAttachments();
            armAttachments.Show();
 
        }
    }
}
 
``` 
 
using System; 
using System.Drawing;
using System.Windows.Forms;

namespace CustWeaps { public partial class Sidearms : Form { public Sidearms() { InitializeComponent(); }
    private void button1_Click(object sender, EventArgs e)
    {
        contextMenuStrip1.Show(button1, new Point(0, button1.Height));
    }
 
    private void automaticsToolStripMenuItem_Click(object sender, EventArgs e)
    {
        Hide();
        Automatics automatics = new Automatics();
        automatics.Show();
    }
 
    private void revolversToolStripMenuItem_Click(object sender, EventArgs e)
    {
        Hide();
        Revolvers revolvers = new Revolvers();
        revolvers.Show();
    }
}
}
 
```
 
namespace CustWeaps
{
    partial class Sidearms
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.IContainer components = null;
 
        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }
 
        #region Windows Form Designer generated code
 
        /// <summary>
        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        /// </summary>
        private void InitializeComponent()
        {
            this.components = new System.ComponentModel.Container();
            this.button1 = new System.Windows.Forms.Button();
            this.contextMenuStrip1 = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.automaticsToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.revolversToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.contextMenuStrip1.SuspendLayout();
            this.SuspendLayout();
            // 
            // button1
            // 
            this.button1.Location = new System.Drawing.Point(347, 198);
            this.button1.Name = "button1";
            this.button1.Size = new System.Drawing.Size(145, 23);
            this.button1.TabIndex = 0;
            this.button1.Text = "Sidearm Choice";
            this.button1.UseVisualStyleBackColor = true;
            this.button1.Click += new System.EventHandler(this.button1_Click);
            // 
            // contextMenuStrip1
            // 
            this.contextMenuStrip1.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.automaticsToolStripMenuItem,
            this.revolversToolStripMenuItem});
            this.contextMenuStrip1.Name = "contextMenuStrip1";
            this.contextMenuStrip1.Size = new System.Drawing.Size(181, 70);
            // 
            // automaticsToolStripMenuItem
            // 
            this.automaticsToolStripMenuItem.Name = "automaticsToolStripMenuItem";
            this.automaticsToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
            this.automaticsToolStripMenuItem.Text = "Automatics";
            this.automaticsToolStripMenuItem.Click += new System.EventHandler(this.automaticsToolStripMenuItem_Click);
            // 
            // revolversToolStripMenuItem
            // 
            this.revolversToolStripMenuItem.Name = "revolversToolStripMenuItem";
            this.revolversToolStripMenuItem.Size = new System.Drawing.Size(180, 22);
            this.revolversToolStripMenuItem.Text = "Revolvers";
            this.revolversToolStripMenuItem.Click += new System.EventHandler(this.revolversToolStripMenuItem_Click);
            // 
            // Sidearms
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.button1);
            this.Name = "Sidearms";
            this.Text = "Sidearms";
            this.contextMenuStrip1.ResumeLayout(false);
            this.ResumeLayout(false);
 
        }
 
        #endregion
 
        private System.Windows.Forms.Button button1;
        private System.Windows.Forms.ContextMenuStrip contextMenuStrip1;
        private System.Windows.Forms.ToolStripMenuItem automaticsToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem revolversToolStripMenuItem;
    }
}
 
```
 
using System; using System.Windows.Forms;
namespace CustWeaps {
public partial class sideArmAttachments : Form
{
 
    public static string SetValueForRifle = "";
    public static string SetValueForRifle2 = "";
 
 
    public sideArmAttachments()
    {
        InitializeComponent();
        int index = comboBox1.FindString(comboBox1.Text);
        comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
        comboBox1.SelectedIndex = index;
 
 
        SetValueForRifle = comboBox1.Text;
 
        int index2 = comboBox2.FindString(comboBox2.Text);
        comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
        comboBox2.SelectedIndex = index2;
 
 
        SetValueForRifle2 = comboBox2.Text;
 
 
    }
 
 
    private void button1_Click(object sender, EventArgs e)
    {
        int index = comboBox1.FindString(comboBox1.Text);
        comboBox1.SelectedIndex = comboBox1.FindStringExact("comboBox1");
        comboBox1.SelectedIndex = index;
 
 
        SetValueForRifle = comboBox1.Text;
 
        int index2 = comboBox2.FindString(comboBox2.Text);
        comboBox2.SelectedIndex = comboBox2.FindStringExact("comboBox2");
        comboBox2.SelectedIndex = index2;
 
 
        SetValueForRifle2 = comboBox2.Text;
 
        Hide();
        Form5 form5 = new Form5();
        form5.Show();
 
    }
}
}
 
```

namespace CustWeaps
{
    partial class sideArmAttachments
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.IContainer components = null;
 
        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }
 
        #region Windows Form Designer generated code
 
        /// <summary>
        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        /// </summary>
        private void InitializeComponent()
        {
            this.label1 = new System.Windows.Forms.Label();
            this.label2 = new System.Windows.Forms.Label();
            this.comboBox1 = new System.Windows.Forms.ComboBox();
            this.comboBox2 = new System.Windows.Forms.ComboBox();
            this.button1 = new System.Windows.Forms.Button();
            this.SuspendLayout();
            // 
            // label1
            // 
            this.label1.AutoSize = true;
            this.label1.Location = new System.Drawing.Point(396, 194);
            this.label1.Name = "label1";
            this.label1.Size = new System.Drawing.Size(40, 13);
            this.label1.TabIndex = 0;
            this.label1.Text = "Muzzle";
            // 
            // label2
            // 
            this.label2.AutoSize = true;
            this.label2.Location = new System.Drawing.Point(382, 224);
            this.label2.Name = "label2";
            this.label2.Size = new System.Drawing.Size(54, 13);
            this.label2.TabIndex = 1;
            this.label2.Text = "Railmount";
            // 
            // comboBox1
            // 
            this.comboBox1.FormattingEnabled = true;
            this.comboBox1.Items.AddRange(new object[] {
            "None",
            "Suppressor",
            "Compensator"});
            this.comboBox1.Location = new System.Drawing.Point(437, 194);
            this.comboBox1.Name = "comboBox1";
            this.comboBox1.Size = new System.Drawing.Size(121, 21);
            this.comboBox1.TabIndex = 2;
            // 
            // comboBox2
            // 
            this.comboBox2.FormattingEnabled = true;
            this.comboBox2.Items.AddRange(new object[] {
            "None",
            "Flashlight",
            "Laser",
            "Match Weight"});
            this.comboBox2.Location = new System.Drawing.Point(437, 221);
            this.comboBox2.Name = "comboBox2";
            this.comboBox2.Size = new System.Drawing.Size(121, 21);
            this.comboBox2.TabIndex = 3;
            // 
            // button1
            // 
            this.button1.Location = new System.Drawing.Point(713, 415);
            this.button1.Name = "button1";
            this.button1.Size = new System.Drawing.Size(75, 23);
            this.button1.TabIndex = 4;
            this.button1.Text = "Continue";
            this.button1.UseVisualStyleBackColor = true;
            this.button1.Click += new System.EventHandler(this.button1_Click);
            // 
            // sideArmAttachments
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.button1);
            this.Controls.Add(this.comboBox2);
            this.Controls.Add(this.comboBox1);
            this.Controls.Add(this.label2);
            this.Controls.Add(this.label1);
            this.Name = "sideArmAttachments";
            this.Text = "Sidearm Attachments";
            this.ResumeLayout(false);
            this.PerformLayout();
 
        }
 
        #endregion
 
        private System.Windows.Forms.Label label1;
        private System.Windows.Forms.Label label2;
        private System.Windows.Forms.ComboBox comboBox1;
        private System.Windows.Forms.ComboBox comboBox2;
        private System.Windows.Forms.Button button1;
    }
 
 
