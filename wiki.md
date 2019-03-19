namespace CustWeaps
{
    partial class AssualtRifles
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
            "Mini14 : 5.56x45mm",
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
            "AMD-65 : 5.56x45mm",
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

        private System.Windows.Forms.ComboBox comboBox1;
        private System.Windows.Forms.Button button1;
    }
}





using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Diagnostics;

namespace CustWeaps
{
    public partial class AssualtRifles : Form
    {
        public AssualtRifles()
        {
            InitializeComponent();


            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if(comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }
          

        }


        public void button1_Click(object sender, EventArgs e)
        {

                Hide();
                Form2 form2 = new Form2();
                form2.Show();
            
        }

       
    }
}



namespace CustWeaps
{
    partial class Automatics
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
            "CZ-75 :  9x19mm",
            "CZ-75 : 10x25mm",
            "S&W 59 :  9x19mm",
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Automatics : Form
    {
        public Automatics()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }
    }
}


namespace CustWeaps
{
    partial class BattleRifles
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
            this.button1.Click += new System.EventHandler(this.button1_Click_1);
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class BattleRifles : Form
    {
        public BattleRifles()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }

        public void button1_Click(object sender, EventArgs e)
        {

            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }

        private void button1_Click_1(object sender, EventArgs e)
        {
            Hide();
            Form2 form2 = new Form2();
            form2.Show();


        }
    }
}



namespace CustWeaps
{
    partial class BaseWeapon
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


using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class BaseWeapon : Form
    {
        public BaseWeapon()
        {
            InitializeComponent();
        }

        private void WeaponChoice_Click(object sender, EventArgs e)
        {
            contextMenuStrip1.Show(WeaponChoice, new Point(0, WeaponChoice.Height));
            

        }


        private void Load_Click(object sender, EventArgs e)
        {


            Hide();
            Form6 form6 = new Form6();
            form6.Show();

        }

        private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
        {

        }

        private void assualtRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            AssualtRifles assualtRifles = new AssualtRifles();
            assualtRifles.Show();
        }


        private void battleRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            BattleRifles battleRifles = new BattleRifles();
            battleRifles.Show();
        }

        private void sMGsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            SMGs sMGs = new SMGs();
            sMGs.Show();
        }

        private void lMGsGPMGsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            LMGs lMGs = new LMGs();
            lMGs.Show();
        }

        private void shotgunsToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            Shotguns shotguns = new Shotguns();
            shotguns.Show();
        }

        private void sniperRiflesToolStripMenuItem_Click(object sender, EventArgs e)
        {
            Hide();
            SniperRifles sniperRifles = new SniperRifles();
            sniperRifles.Show();
        }
    }
}


namespace CustWeaps
{
    partial class Form2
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
            this.contextMenuStrip2 = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.standardToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.lightweightToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.heavyDutyToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.contextMenuStrip3 = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.standardToolStripMenuItem2 = new System.Windows.Forms.ToolStripMenuItem();
            this.lightToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.heavyMatchBareMuzzleToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.standardThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.lightwieghtThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.heavyMatchThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.standardFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.lightwieghtFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.heavyMatchFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.standardBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.lightweightBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.heavyMatchBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedStandardBareMuzzelToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedLightweightBareMuzzelToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedHeavyBarrelBareMuzzelToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedStandardThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedHeavyMatchThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedStanardFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedLightweightFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedHeavyMatchFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffStandardBareMuzzleToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffLightweightBareMuzzleToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.elongatedHeavyMatchBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffStandardBareMuzzleToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffLightweightBareMuzzleToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffHeavyMatchBareMuzzleToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffLightweightThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffHeavyMatchThrededToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffStandardFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffLightweightFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffHeavyMatchFlashHiderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffStandardBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffLightweightBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.sawnOffHeavyMatchBreakToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.contextMenuStrip4 = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.woodToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.syntheticToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.wireUnderfolderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.wireSidefolderToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.syntheticToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.wireTelescopicunavlableIfStandardToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.syntheticSidefolderunavlableIfStandardToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.syntheticTelescopicunavlableIfStandardToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.contextMenuStrip5 = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.shortToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.longToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.shortToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.standardRailedToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.longRailedToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.shortRailedToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.standardGripToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.shortGripToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.shortGripToolStripMenuItem1 = new System.Windows.Forms.ToolStripMenuItem();
            this.standardRailedGripToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.longRailedGripToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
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
            this.contextMenuStrip2.SuspendLayout();
            this.contextMenuStrip3.SuspendLayout();
            this.contextMenuStrip4.SuspendLayout();
            this.contextMenuStrip5.SuspendLayout();
            this.SuspendLayout();
            // 
            // contextMenuStrip2
            // 
            this.contextMenuStrip2.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.standardToolStripMenuItem1,
            this.lightweightToolStripMenuItem,
            this.heavyDutyToolStripMenuItem});
            this.contextMenuStrip2.Name = "contextMenuStrip2";
            this.contextMenuStrip2.Size = new System.Drawing.Size(138, 70);
            // 
            // standardToolStripMenuItem1
            // 
            this.standardToolStripMenuItem1.Name = "standardToolStripMenuItem1";
            this.standardToolStripMenuItem1.Size = new System.Drawing.Size(137, 22);
            this.standardToolStripMenuItem1.Text = "Standard";
            // 
            // lightweightToolStripMenuItem
            // 
            this.lightweightToolStripMenuItem.Name = "lightweightToolStripMenuItem";
            this.lightweightToolStripMenuItem.Size = new System.Drawing.Size(137, 22);
            this.lightweightToolStripMenuItem.Text = "Lightweight";
            // 
            // heavyDutyToolStripMenuItem
            // 
            this.heavyDutyToolStripMenuItem.Name = "heavyDutyToolStripMenuItem";
            this.heavyDutyToolStripMenuItem.Size = new System.Drawing.Size(137, 22);
            this.heavyDutyToolStripMenuItem.Text = "Heavy Duty";
            // 
            // contextMenuStrip3
            // 
            this.contextMenuStrip3.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.standardToolStripMenuItem2,
            this.lightToolStripMenuItem,
            this.heavyMatchBareMuzzleToolStripMenuItem,
            this.standardThrededToolStripMenuItem,
            this.lightwieghtThrededToolStripMenuItem,
            this.heavyMatchThrededToolStripMenuItem,
            this.standardFlashHiderToolStripMenuItem,
            this.lightwieghtFlashHiderToolStripMenuItem,
            this.heavyMatchFlashHiderToolStripMenuItem,
            this.standardBreakToolStripMenuItem,
            this.lightweightBreakToolStripMenuItem,
            this.heavyMatchBreakToolStripMenuItem,
            this.elongatedStandardBareMuzzelToolStripMenuItem,
            this.elongatedLightweightBareMuzzelToolStripMenuItem,
            this.elongatedHeavyBarrelBareMuzzelToolStripMenuItem,
            this.elongatedStandardThrededToolStripMenuItem,
            this.elongatedToolStripMenuItem,
            this.elongatedHeavyMatchThrededToolStripMenuItem,
            this.elongatedStanardFlashHiderToolStripMenuItem,
            this.elongatedLightweightFlashHiderToolStripMenuItem,
            this.elongatedHeavyMatchFlashHiderToolStripMenuItem,
            this.sawnOffStandardBareMuzzleToolStripMenuItem,
            this.sawnOffLightweightBareMuzzleToolStripMenuItem,
            this.elongatedHeavyMatchBreakToolStripMenuItem,
            this.sawnOffStandardBareMuzzleToolStripMenuItem1,
            this.sawnOffLightweightBareMuzzleToolStripMenuItem1,
            this.sawnOffHeavyMatchBareMuzzleToolStripMenuItem,
            this.sawnOffToolStripMenuItem,
            this.sawnOffLightweightThrededToolStripMenuItem,
            this.sawnOffHeavyMatchThrededToolStripMenuItem,
            this.sawnOffStandardFlashHiderToolStripMenuItem,
            this.sawnOffLightweightFlashHiderToolStripMenuItem,
            this.sawnOffHeavyMatchFlashHiderToolStripMenuItem,
            this.sawnOffStandardBreakToolStripMenuItem,
            this.sawnOffLightweightBreakToolStripMenuItem,
            this.sawnOffHeavyMatchBreakToolStripMenuItem});
            this.contextMenuStrip3.Name = "contextMenuStrip3";
            this.contextMenuStrip3.Size = new System.Drawing.Size(275, 796);
            // 
            // standardToolStripMenuItem2
            // 
            this.standardToolStripMenuItem2.Name = "standardToolStripMenuItem2";
            this.standardToolStripMenuItem2.Size = new System.Drawing.Size(274, 22);
            this.standardToolStripMenuItem2.Text = "Standard - bare muzzle";
            // 
            // lightToolStripMenuItem
            // 
            this.lightToolStripMenuItem.Name = "lightToolStripMenuItem";
            this.lightToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.lightToolStripMenuItem.Text = "Lightwhieght - bare muzzle";
            // 
            // heavyMatchBareMuzzleToolStripMenuItem
            // 
            this.heavyMatchBareMuzzleToolStripMenuItem.Name = "heavyMatchBareMuzzleToolStripMenuItem";
            this.heavyMatchBareMuzzleToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.heavyMatchBareMuzzleToolStripMenuItem.Text = "Heavy Match - bare muzzle";
            // 
            // standardThrededToolStripMenuItem
            // 
            this.standardThrededToolStripMenuItem.Name = "standardThrededToolStripMenuItem";
            this.standardThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.standardThrededToolStripMenuItem.Text = "Standard - threded ";
            // 
            // lightwieghtThrededToolStripMenuItem
            // 
            this.lightwieghtThrededToolStripMenuItem.Name = "lightwieghtThrededToolStripMenuItem";
            this.lightwieghtThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.lightwieghtThrededToolStripMenuItem.Text = "Lightwieght - threded";
            // 
            // heavyMatchThrededToolStripMenuItem
            // 
            this.heavyMatchThrededToolStripMenuItem.Name = "heavyMatchThrededToolStripMenuItem";
            this.heavyMatchThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.heavyMatchThrededToolStripMenuItem.Text = "Heavy Match - threded";
            // 
            // standardFlashHiderToolStripMenuItem
            // 
            this.standardFlashHiderToolStripMenuItem.Name = "standardFlashHiderToolStripMenuItem";
            this.standardFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.standardFlashHiderToolStripMenuItem.Text = "Standard - flash hider";
            // 
            // lightwieghtFlashHiderToolStripMenuItem
            // 
            this.lightwieghtFlashHiderToolStripMenuItem.Name = "lightwieghtFlashHiderToolStripMenuItem";
            this.lightwieghtFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.lightwieghtFlashHiderToolStripMenuItem.Text = "Lightwieght - flash hider";
            // 
            // heavyMatchFlashHiderToolStripMenuItem
            // 
            this.heavyMatchFlashHiderToolStripMenuItem.Name = "heavyMatchFlashHiderToolStripMenuItem";
            this.heavyMatchFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.heavyMatchFlashHiderToolStripMenuItem.Text = "Heavy Match - flash hider";
            // 
            // standardBreakToolStripMenuItem
            // 
            this.standardBreakToolStripMenuItem.Name = "standardBreakToolStripMenuItem";
            this.standardBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.standardBreakToolStripMenuItem.Text = "Standard - break";
            // 
            // lightweightBreakToolStripMenuItem
            // 
            this.lightweightBreakToolStripMenuItem.Name = "lightweightBreakToolStripMenuItem";
            this.lightweightBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.lightweightBreakToolStripMenuItem.Text = "Lightweight - break";
            // 
            // heavyMatchBreakToolStripMenuItem
            // 
            this.heavyMatchBreakToolStripMenuItem.Name = "heavyMatchBreakToolStripMenuItem";
            this.heavyMatchBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.heavyMatchBreakToolStripMenuItem.Text = "Heavy Match - break";
            // 
            // elongatedStandardBareMuzzelToolStripMenuItem
            // 
            this.elongatedStandardBareMuzzelToolStripMenuItem.Name = "elongatedStandardBareMuzzelToolStripMenuItem";
            this.elongatedStandardBareMuzzelToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedStandardBareMuzzelToolStripMenuItem.Text = "Elongated Standard - bare muzzel";
            // 
            // elongatedLightweightBareMuzzelToolStripMenuItem
            // 
            this.elongatedLightweightBareMuzzelToolStripMenuItem.Name = "elongatedLightweightBareMuzzelToolStripMenuItem";
            this.elongatedLightweightBareMuzzelToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedLightweightBareMuzzelToolStripMenuItem.Text = "Elongated Lightweight - bare muzzel";
            // 
            // elongatedHeavyBarrelBareMuzzelToolStripMenuItem
            // 
            this.elongatedHeavyBarrelBareMuzzelToolStripMenuItem.Name = "elongatedHeavyBarrelBareMuzzelToolStripMenuItem";
            this.elongatedHeavyBarrelBareMuzzelToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedHeavyBarrelBareMuzzelToolStripMenuItem.Text = "Elongated Heavy Match - bare muzzle";
            // 
            // elongatedStandardThrededToolStripMenuItem
            // 
            this.elongatedStandardThrededToolStripMenuItem.Name = "elongatedStandardThrededToolStripMenuItem";
            this.elongatedStandardThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedStandardThrededToolStripMenuItem.Text = "Elongated Standard - threded";
            // 
            // elongatedToolStripMenuItem
            // 
            this.elongatedToolStripMenuItem.Name = "elongatedToolStripMenuItem";
            this.elongatedToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedToolStripMenuItem.Text = "Elongated Lightweight - threded";
            // 
            // elongatedHeavyMatchThrededToolStripMenuItem
            // 
            this.elongatedHeavyMatchThrededToolStripMenuItem.Name = "elongatedHeavyMatchThrededToolStripMenuItem";
            this.elongatedHeavyMatchThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedHeavyMatchThrededToolStripMenuItem.Text = "Elongated Heavy Match - threded";
            // 
            // elongatedStanardFlashHiderToolStripMenuItem
            // 
            this.elongatedStanardFlashHiderToolStripMenuItem.Name = "elongatedStanardFlashHiderToolStripMenuItem";
            this.elongatedStanardFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedStanardFlashHiderToolStripMenuItem.Text = "Elongated Stanard - flash hider";
            // 
            // elongatedLightweightFlashHiderToolStripMenuItem
            // 
            this.elongatedLightweightFlashHiderToolStripMenuItem.Name = "elongatedLightweightFlashHiderToolStripMenuItem";
            this.elongatedLightweightFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedLightweightFlashHiderToolStripMenuItem.Text = "Elongated Lightweight - flash hider";
            // 
            // elongatedHeavyMatchFlashHiderToolStripMenuItem
            // 
            this.elongatedHeavyMatchFlashHiderToolStripMenuItem.Name = "elongatedHeavyMatchFlashHiderToolStripMenuItem";
            this.elongatedHeavyMatchFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedHeavyMatchFlashHiderToolStripMenuItem.Text = "Elongated Heavy Match - flash hider";
            // 
            // sawnOffStandardBareMuzzleToolStripMenuItem
            // 
            this.sawnOffStandardBareMuzzleToolStripMenuItem.Name = "sawnOffStandardBareMuzzleToolStripMenuItem";
            this.sawnOffStandardBareMuzzleToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffStandardBareMuzzleToolStripMenuItem.Text = "Elongated Standard - break";
            // 
            // sawnOffLightweightBareMuzzleToolStripMenuItem
            // 
            this.sawnOffLightweightBareMuzzleToolStripMenuItem.Name = "sawnOffLightweightBareMuzzleToolStripMenuItem";
            this.sawnOffLightweightBareMuzzleToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffLightweightBareMuzzleToolStripMenuItem.Text = "Elongated Lightweight - break";
            // 
            // elongatedHeavyMatchBreakToolStripMenuItem
            // 
            this.elongatedHeavyMatchBreakToolStripMenuItem.Name = "elongatedHeavyMatchBreakToolStripMenuItem";
            this.elongatedHeavyMatchBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.elongatedHeavyMatchBreakToolStripMenuItem.Text = "Elongated Heavy Match - break";
            // 
            // sawnOffStandardBareMuzzleToolStripMenuItem1
            // 
            this.sawnOffStandardBareMuzzleToolStripMenuItem1.Name = "sawnOffStandardBareMuzzleToolStripMenuItem1";
            this.sawnOffStandardBareMuzzleToolStripMenuItem1.Size = new System.Drawing.Size(274, 22);
            this.sawnOffStandardBareMuzzleToolStripMenuItem1.Text = "Sawn Off Standard - bare muzzle";
            // 
            // sawnOffLightweightBareMuzzleToolStripMenuItem1
            // 
            this.sawnOffLightweightBareMuzzleToolStripMenuItem1.Name = "sawnOffLightweightBareMuzzleToolStripMenuItem1";
            this.sawnOffLightweightBareMuzzleToolStripMenuItem1.Size = new System.Drawing.Size(274, 22);
            this.sawnOffLightweightBareMuzzleToolStripMenuItem1.Text = "Sawn Off Lightweight - bare muzzle";
            // 
            // sawnOffHeavyMatchBareMuzzleToolStripMenuItem
            // 
            this.sawnOffHeavyMatchBareMuzzleToolStripMenuItem.Name = "sawnOffHeavyMatchBareMuzzleToolStripMenuItem";
            this.sawnOffHeavyMatchBareMuzzleToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffHeavyMatchBareMuzzleToolStripMenuItem.Text = "Sawn Off Heavy Match - bare muzzle";
            // 
            // sawnOffToolStripMenuItem
            // 
            this.sawnOffToolStripMenuItem.Name = "sawnOffToolStripMenuItem";
            this.sawnOffToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffToolStripMenuItem.Text = "Sawn Off Standard - threded";
            // 
            // sawnOffLightweightThrededToolStripMenuItem
            // 
            this.sawnOffLightweightThrededToolStripMenuItem.Name = "sawnOffLightweightThrededToolStripMenuItem";
            this.sawnOffLightweightThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffLightweightThrededToolStripMenuItem.Text = "Sawn Off  Lightweight - threded";
            // 
            // sawnOffHeavyMatchThrededToolStripMenuItem
            // 
            this.sawnOffHeavyMatchThrededToolStripMenuItem.Name = "sawnOffHeavyMatchThrededToolStripMenuItem";
            this.sawnOffHeavyMatchThrededToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffHeavyMatchThrededToolStripMenuItem.Text = "Sawn Off Heavy Match - threded ";
            // 
            // sawnOffStandardFlashHiderToolStripMenuItem
            // 
            this.sawnOffStandardFlashHiderToolStripMenuItem.Name = "sawnOffStandardFlashHiderToolStripMenuItem";
            this.sawnOffStandardFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffStandardFlashHiderToolStripMenuItem.Text = "Sawn Off Standard - flash hider";
            // 
            // sawnOffLightweightFlashHiderToolStripMenuItem
            // 
            this.sawnOffLightweightFlashHiderToolStripMenuItem.Name = "sawnOffLightweightFlashHiderToolStripMenuItem";
            this.sawnOffLightweightFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffLightweightFlashHiderToolStripMenuItem.Text = "Sawn Off Lightweight - flash hider";
            // 
            // sawnOffHeavyMatchFlashHiderToolStripMenuItem
            // 
            this.sawnOffHeavyMatchFlashHiderToolStripMenuItem.Name = "sawnOffHeavyMatchFlashHiderToolStripMenuItem";
            this.sawnOffHeavyMatchFlashHiderToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffHeavyMatchFlashHiderToolStripMenuItem.Text = "Sawn Off Heavy Match - flash hider";
            // 
            // sawnOffStandardBreakToolStripMenuItem
            // 
            this.sawnOffStandardBreakToolStripMenuItem.Name = "sawnOffStandardBreakToolStripMenuItem";
            this.sawnOffStandardBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffStandardBreakToolStripMenuItem.Text = "Sawn Off Standard - break";
            // 
            // sawnOffLightweightBreakToolStripMenuItem
            // 
            this.sawnOffLightweightBreakToolStripMenuItem.Name = "sawnOffLightweightBreakToolStripMenuItem";
            this.sawnOffLightweightBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffLightweightBreakToolStripMenuItem.Text = "Sawn Off Lightweight - break ";
            // 
            // sawnOffHeavyMatchBreakToolStripMenuItem
            // 
            this.sawnOffHeavyMatchBreakToolStripMenuItem.Name = "sawnOffHeavyMatchBreakToolStripMenuItem";
            this.sawnOffHeavyMatchBreakToolStripMenuItem.Size = new System.Drawing.Size(274, 22);
            this.sawnOffHeavyMatchBreakToolStripMenuItem.Text = "Sawn Off Heavy Match - break";
            // 
            // contextMenuStrip4
            // 
            this.contextMenuStrip4.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.woodToolStripMenuItem,
            this.syntheticToolStripMenuItem,
            this.wireUnderfolderToolStripMenuItem,
            this.wireSidefolderToolStripMenuItem,
            this.syntheticToolStripMenuItem1,
            this.wireTelescopicunavlableIfStandardToolStripMenuItem,
            this.syntheticSidefolderunavlableIfStandardToolStripMenuItem,
            this.syntheticTelescopicunavlableIfStandardToolStripMenuItem});
            this.contextMenuStrip4.Name = "contextMenuStrip4";
            this.contextMenuStrip4.Size = new System.Drawing.Size(183, 180);
            // 
            // woodToolStripMenuItem
            // 
            this.woodToolStripMenuItem.Name = "woodToolStripMenuItem";
            this.woodToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.woodToolStripMenuItem.Text = "Standard";
            // 
            // syntheticToolStripMenuItem
            // 
            this.syntheticToolStripMenuItem.Name = "syntheticToolStripMenuItem";
            this.syntheticToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.syntheticToolStripMenuItem.Text = "Synthetic";
            // 
            // wireUnderfolderToolStripMenuItem
            // 
            this.wireUnderfolderToolStripMenuItem.Name = "wireUnderfolderToolStripMenuItem";
            this.wireUnderfolderToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.wireUnderfolderToolStripMenuItem.Text = "Wood";
            // 
            // wireSidefolderToolStripMenuItem
            // 
            this.wireSidefolderToolStripMenuItem.Name = "wireSidefolderToolStripMenuItem";
            this.wireSidefolderToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.wireSidefolderToolStripMenuItem.Text = "Wire Underfolder";
            // 
            // syntheticToolStripMenuItem1
            // 
            this.syntheticToolStripMenuItem1.Name = "syntheticToolStripMenuItem1";
            this.syntheticToolStripMenuItem1.Size = new System.Drawing.Size(182, 22);
            this.syntheticToolStripMenuItem1.Text = "Wire Sidefolder";
            // 
            // wireTelescopicunavlableIfStandardToolStripMenuItem
            // 
            this.wireTelescopicunavlableIfStandardToolStripMenuItem.Name = "wireTelescopicunavlableIfStandardToolStripMenuItem";
            this.wireTelescopicunavlableIfStandardToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.wireTelescopicunavlableIfStandardToolStripMenuItem.Text = "Wire Telescopic";
            // 
            // syntheticSidefolderunavlableIfStandardToolStripMenuItem
            // 
            this.syntheticSidefolderunavlableIfStandardToolStripMenuItem.Name = "syntheticSidefolderunavlableIfStandardToolStripMenuItem";
            this.syntheticSidefolderunavlableIfStandardToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.syntheticSidefolderunavlableIfStandardToolStripMenuItem.Text = "Synthetic Sidefolder";
            // 
            // syntheticTelescopicunavlableIfStandardToolStripMenuItem
            // 
            this.syntheticTelescopicunavlableIfStandardToolStripMenuItem.Name = "syntheticTelescopicunavlableIfStandardToolStripMenuItem";
            this.syntheticTelescopicunavlableIfStandardToolStripMenuItem.Size = new System.Drawing.Size(182, 22);
            this.syntheticTelescopicunavlableIfStandardToolStripMenuItem.Text = "Synthetic Telescopic";
            // 
            // contextMenuStrip5
            // 
            this.contextMenuStrip5.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.shortToolStripMenuItem,
            this.longToolStripMenuItem,
            this.shortToolStripMenuItem1,
            this.standardRailedToolStripMenuItem,
            this.longRailedToolStripMenuItem,
            this.shortRailedToolStripMenuItem,
            this.standardGripToolStripMenuItem,
            this.shortGripToolStripMenuItem,
            this.shortGripToolStripMenuItem1,
            this.standardRailedGripToolStripMenuItem,
            this.longRailedGripToolStripMenuItem});
            this.contextMenuStrip5.Name = "contextMenuStrip5";
            this.contextMenuStrip5.Size = new System.Drawing.Size(182, 246);
            // 
            // shortToolStripMenuItem
            // 
            this.shortToolStripMenuItem.Name = "shortToolStripMenuItem";
            this.shortToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.shortToolStripMenuItem.Text = "Standard";
            // 
            // longToolStripMenuItem
            // 
            this.longToolStripMenuItem.Name = "longToolStripMenuItem";
            this.longToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.longToolStripMenuItem.Text = "Long";
            // 
            // shortToolStripMenuItem1
            // 
            this.shortToolStripMenuItem1.Name = "shortToolStripMenuItem1";
            this.shortToolStripMenuItem1.Size = new System.Drawing.Size(181, 22);
            this.shortToolStripMenuItem1.Text = "Short";
            // 
            // standardRailedToolStripMenuItem
            // 
            this.standardRailedToolStripMenuItem.Name = "standardRailedToolStripMenuItem";
            this.standardRailedToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.standardRailedToolStripMenuItem.Text = "Standard Railed";
            // 
            // longRailedToolStripMenuItem
            // 
            this.longRailedToolStripMenuItem.Name = "longRailedToolStripMenuItem";
            this.longRailedToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.longRailedToolStripMenuItem.Text = "Long Railed";
            // 
            // shortRailedToolStripMenuItem
            // 
            this.shortRailedToolStripMenuItem.Name = "shortRailedToolStripMenuItem";
            this.shortRailedToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.shortRailedToolStripMenuItem.Text = "Short Railed";
            // 
            // standardGripToolStripMenuItem
            // 
            this.standardGripToolStripMenuItem.Name = "standardGripToolStripMenuItem";
            this.standardGripToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.standardGripToolStripMenuItem.Text = "Standard Grip";
            // 
            // shortGripToolStripMenuItem
            // 
            this.shortGripToolStripMenuItem.Name = "shortGripToolStripMenuItem";
            this.shortGripToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.shortGripToolStripMenuItem.Text = "Long Grip";
            // 
            // shortGripToolStripMenuItem1
            // 
            this.shortGripToolStripMenuItem1.Name = "shortGripToolStripMenuItem1";
            this.shortGripToolStripMenuItem1.Size = new System.Drawing.Size(181, 22);
            this.shortGripToolStripMenuItem1.Text = "Short Grip";
            // 
            // standardRailedGripToolStripMenuItem
            // 
            this.standardRailedGripToolStripMenuItem.Name = "standardRailedGripToolStripMenuItem";
            this.standardRailedGripToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.standardRailedGripToolStripMenuItem.Text = "Standard Railed Grip";
            // 
            // longRailedGripToolStripMenuItem
            // 
            this.longRailedGripToolStripMenuItem.Name = "longRailedGripToolStripMenuItem";
            this.longRailedGripToolStripMenuItem.Size = new System.Drawing.Size(181, 22);
            this.longRailedGripToolStripMenuItem.Text = "Long Railed Grip";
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
            "Standard",
            "Railed",
            "Flattop",
            "Railed Flattop",
            "Scope Rings",
            "Scope Rings Flattop"});
            this.comboBox1.Location = new System.Drawing.Point(465, 86);
            this.comboBox1.Name = "comboBox1";
            this.comboBox1.Size = new System.Drawing.Size(210, 21);
            this.comboBox1.TabIndex = 17;
            // 
            // comboBox2
            // 
            this.comboBox2.FormattingEnabled = true;
            this.comboBox2.Items.AddRange(new object[] {
            "None",
            "Lightweight",
            "Heavy Duty"});
            this.comboBox2.Location = new System.Drawing.Point(465, 116);
            this.comboBox2.Name = "comboBox2";
            this.comboBox2.Size = new System.Drawing.Size(210, 21);
            this.comboBox2.TabIndex = 18;
            // 
            // comboBox3
            // 
            this.comboBox3.FormattingEnabled = true;
            this.comboBox3.Items.AddRange(new object[] {
            "Standard - Bare Muzzle",
            "Light - Bare Muzzle",
            "Heavy - Bare Muzzle",
            "Standard -Threaded",
            "Light -Threaded",
            "Heavy -Threaded",
            "Standard - Flash Hider",
            "Light - Flash Hider",
            "Heavy - Flash Hider",
            "Elongated Standard - Bare Muzzle",
            "Elongated Light - Bare Muzzle",
            "Elongated Heavy - Bare Muzzle",
            "Elongated Standard -Threaded",
            "Elongated Light -Threaded",
            "Elongated Heavy -Threaded",
            "Elongated Standard - Flash Hider",
            "Elongated Light - Flash Hider",
            "Elongated Heavy - Flash Hider",
            "Sawn-off Standard - Bare Muzzle",
            "Sawn-off Light - Bare Muzzle",
            "Sawn-off Heavy - Bare Muzzle",
            "Sawn-off Standard - Threaded",
            "Sawn-off Light - Threaded",
            "Sawn-off Heavy - Threaded",
            "Sawn-off Standard - Flash Hider",
            "Sawn-off Light - Flash Hider",
            "Sawn-off Heavy - Flash Hider"});
            this.comboBox3.Location = new System.Drawing.Point(465, 143);
            this.comboBox3.Name = "comboBox3";
            this.comboBox3.Size = new System.Drawing.Size(210, 21);
            this.comboBox3.TabIndex = 19;
            // 
            // comboBox4
            // 
            this.comboBox4.FormattingEnabled = true;
            this.comboBox4.Items.AddRange(new object[] {
            "Standard",
            "Synthetic",
            "Wood ",
            "Wire Underfolding",
            "Synthetic Sidefolding",
            "Wire Sidefolding",
            "Synthetic Telescopic",
            "Wire Telescopic",
            "None"});
            this.comboBox4.Location = new System.Drawing.Point(465, 183);
            this.comboBox4.Name = "comboBox4";
            this.comboBox4.Size = new System.Drawing.Size(210, 21);
            this.comboBox4.TabIndex = 20;
            // 
            // comboBox5
            // 
            this.comboBox5.FormattingEnabled = true;
            this.comboBox5.Items.AddRange(new object[] {
            "Standard",
            "Long",
            "Short",
            "Standard - Railed",
            "Long - Railed",
            "Short - Railed",
            "Standard - Grip",
            "Long - Grip",
            "Short - Grip",
            "Standard - Railed Grip",
            "Long - Railed Grip"});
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
            this.contextMenuStrip2.ResumeLayout(false);
            this.contextMenuStrip3.ResumeLayout(false);
            this.contextMenuStrip4.ResumeLayout(false);
            this.contextMenuStrip5.ResumeLayout(false);
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion
        private System.Windows.Forms.ContextMenuStrip contextMenuStrip2;
        private System.Windows.Forms.ContextMenuStrip contextMenuStrip3;
        private System.Windows.Forms.ContextMenuStrip contextMenuStrip4;
        private System.Windows.Forms.ContextMenuStrip contextMenuStrip5;
        private System.Windows.Forms.ToolStripMenuItem standardToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem lightweightToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem heavyDutyToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem standardToolStripMenuItem2;
        private System.Windows.Forms.ToolStripMenuItem lightToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem heavyMatchBareMuzzleToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem standardThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem lightwieghtThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem heavyMatchThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem standardFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem lightwieghtFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem heavyMatchFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem standardBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem lightweightBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem heavyMatchBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedStandardBareMuzzelToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedLightweightBareMuzzelToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedHeavyBarrelBareMuzzelToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedStandardThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedHeavyMatchThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedStanardFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedLightweightFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedHeavyMatchFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffStandardBareMuzzleToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffLightweightBareMuzzleToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem elongatedHeavyMatchBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffStandardBareMuzzleToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem sawnOffLightweightBareMuzzleToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem sawnOffHeavyMatchBareMuzzleToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffLightweightThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffHeavyMatchThrededToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffStandardFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffLightweightFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffHeavyMatchFlashHiderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffStandardBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffLightweightBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem sawnOffHeavyMatchBreakToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem woodToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem syntheticToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem wireUnderfolderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem wireSidefolderToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem syntheticToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem wireTelescopicunavlableIfStandardToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem syntheticSidefolderunavlableIfStandardToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem syntheticTelescopicunavlableIfStandardToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem shortToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem longToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem shortToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem standardRailedToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem longRailedToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem shortRailedToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem standardGripToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem shortGripToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem shortGripToolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem standardRailedGripToolStripMenuItem;
        private System.Windows.Forms.ToolStripMenuItem longRailedGripToolStripMenuItem;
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Form2 : Form
    {
        public Form2()
        {
            InitializeComponent();
        }


        public void Continue_Click(object sender, EventArgs e)
        {
            Hide();
            Form4 form4 = new Form4();
            form4.Show();
        }

    }
}



namespace CustWeaps
{
    partial class Form3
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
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



namespace CustWeaps
{
    partial class Form4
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
            "None",
            "1-4x",
            "1-6x",
            "1-8x",
            "1-10x",
            "1-12x",
            "2-10x",
            "2-15x",
            "2-25x",
            "3-7x",
            "3-9x",
            "3-14x",
            "3-18x",
            "3-23x",
            "3-25x",
            "3-27x",
            "3-36x",
            "5-10x",
            "5-20x",
            "5-30x",
            "10-36x",
            "10-40x",
            "10-42x",
            "10-45x",
            "10-46x",
            "10-48x",
            "10-50x",
            "10-52x",
            "10-55x",
            "10-56x",
            "25-56x",
            "25-58x",
            "Red Dot 1-3x"});
            this.comboBox1.Location = new System.Drawing.Point(443, 36);
            this.comboBox1.Name = "comboBox1";
            this.comboBox1.Size = new System.Drawing.Size(215, 21);
            this.comboBox1.TabIndex = 9;
            // 
            // comboBox2
            // 
            this.comboBox2.FormattingEnabled = true;
            this.comboBox2.Items.AddRange(new object[] {
            "Vertical Foregrip",
            "Horizontal Foregrip",
            "AR-15 Pistol Grip",
            "M203 : 40mm",
            "H&K 79 : 40mm",
            "XM148 : 40mm",
            "GP-25 : 40mm Caseless",
            "Flashlight",
            "Mossberg 500 : 12 Gauge",
            "Remington 870 : 12 Gauge",
            "Bayonet"});
            this.comboBox2.Location = new System.Drawing.Point(443, 64);
            this.comboBox2.Name = "comboBox2";
            this.comboBox2.Size = new System.Drawing.Size(215, 21);
            this.comboBox2.TabIndex = 10;
            // 
            // comboBox3
            // 
            this.comboBox3.FormattingEnabled = true;
            this.comboBox3.Items.AddRange(new object[] {
            "None",
            "Flashlight",
            "Laser",
            "Carry Handel",
            "Top Rail Mount"});
            this.comboBox3.Location = new System.Drawing.Point(443, 93);
            this.comboBox3.Name = "comboBox3";
            this.comboBox3.Size = new System.Drawing.Size(215, 21);
            this.comboBox3.TabIndex = 11;
            // 
            // comboBox4
            // 
            this.comboBox4.FormattingEnabled = true;
            this.comboBox4.Items.AddRange(new object[] {
            "None",
            "Suppressor",
            "Compensator",
            "Muzzle Break",
            "Rifle Gernade Break - 22mm Spigot"});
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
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


namespace CustWeaps
{
    partial class Form4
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
            "None",
            "1-4x",
            "1-6x",
            "1-8x",
            "1-10x",
            "1-12x",
            "2-10x",
            "2-15x",
            "2-25x",
            "3-7x",
            "3-9x",
            "3-14x",
            "3-18x",
            "3-23x",
            "3-25x",
            "3-27x",
            "3-36x",
            "5-10x",
            "5-20x",
            "5-30x",
            "10-36x",
            "10-40x",
            "10-42x",
            "10-45x",
            "10-46x",
            "10-48x",
            "10-50x",
            "10-52x",
            "10-55x",
            "10-56x",
            "25-56x",
            "25-58x",
            "Red Dot 1-3x"});
            this.comboBox1.Location = new System.Drawing.Point(443, 36);
            this.comboBox1.Name = "comboBox1";
            this.comboBox1.Size = new System.Drawing.Size(215, 21);
            this.comboBox1.TabIndex = 9;
            // 
            // comboBox2
            // 
            this.comboBox2.FormattingEnabled = true;
            this.comboBox2.Items.AddRange(new object[] {
            "Vertical Foregrip",
            "Horizontal Foregrip",
            "AR-15 Pistol Grip",
            "M203 : 40mm",
            "H&K 79 : 40mm",
            "XM148 : 40mm",
            "GP-25 : 40mm Caseless",
            "Flashlight",
            "Mossberg 500 : 12 Gauge",
            "Remington 870 : 12 Gauge",
            "Bayonet"});
            this.comboBox2.Location = new System.Drawing.Point(443, 64);
            this.comboBox2.Name = "comboBox2";
            this.comboBox2.Size = new System.Drawing.Size(215, 21);
            this.comboBox2.TabIndex = 10;
            // 
            // comboBox3
            // 
            this.comboBox3.FormattingEnabled = true;
            this.comboBox3.Items.AddRange(new object[] {
            "None",
            "Flashlight",
            "Laser",
            "Carry Handel",
            "Top Rail Mount"});
            this.comboBox3.Location = new System.Drawing.Point(443, 93);
            this.comboBox3.Name = "comboBox3";
            this.comboBox3.Size = new System.Drawing.Size(215, 21);
            this.comboBox3.TabIndex = 11;
            // 
            // comboBox4
            // 
            this.comboBox4.FormattingEnabled = true;
            this.comboBox4.Items.AddRange(new object[] {
            "None",
            "Suppressor",
            "Compensator",
            "Muzzle Break",
            "Rifle Gernade Break - 22mm Spigot"});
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

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Form4 : Form
    {
        public Form4()
        {
            InitializeComponent();
        }


        private void Continue_Click(object sender, EventArgs e)
        {
            Hide();
            Form5 form5 = new Form5();
            form5.Show();
        }
    }
}


using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Xml.Serialization;
using System.IO;
using System.Runtime.Serialization.Json;
using Newtonsoft.Json;
using System.Dynamic;



namespace CustWeaps
{
    public partial class Form5 : Form
    {
        public Form5()
        {
            InitializeComponent();
            label1.Text = "Weapon Name";

            label2.Text = "Top Piece";
            label3.Text = "Reciver";
            label4.Text = "Barrel";
            label5.Text = "Stock";
            label6.Text = "Handguard";

            label7.Text = "Optic";
            label8.Text = "Underbarrel";
            label9.Text = "Side Rails";
            label10.Text = "Muzzle";

        }

        public void Finish_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        public void Save_Click(object sender, EventArgs e)
        {


            Hide();
            Form7 form7 = new Form7();
            form7.Show();
        }

    }


}



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Xml.Serialization;
using System.IO;
using System.Runtime.Serialization.Json;
using Newtonsoft.Json;
using System.Dynamic;



namespace CustWeaps
{
    public partial class Form5 : Form
    {
        public Form5()
        {
            InitializeComponent();
            label1.Text = "Weapon Name";

            label2.Text = "Top Piece";
            label3.Text = "Reciver";
            label4.Text = "Barrel";
            label5.Text = "Stock";
            label6.Text = "Handguard";

            label7.Text = "Optic";
            label8.Text = "Underbarrel";
            label9.Text = "Side Rails";
            label10.Text = "Muzzle";

        }

        public void Finish_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        public void Save_Click(object sender, EventArgs e)
        {


            Hide();
            Form7 form7 = new Form7();
            form7.Show();
        }

    }


}


namespace CustWeaps
{
    partial class Form6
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
            this.SavedGun = new System.Windows.Forms.Button();
            this.Load = new System.Windows.Forms.Button();
            this.SuspendLayout();
            // 
            // SavedGun
            // 
            this.SavedGun.Location = new System.Drawing.Point(313, 165);
            this.SavedGun.Name = "SavedGun";
            this.SavedGun.Size = new System.Drawing.Size(212, 23);
            this.SavedGun.TabIndex = 0;
            this.SavedGun.Text = "Select Ptr-loaded Custom Weapon";
            this.SavedGun.UseVisualStyleBackColor = true;
            // 
            // Load
            // 
            this.Load.Location = new System.Drawing.Point(713, 415);
            this.Load.Name = "Load";
            this.Load.Size = new System.Drawing.Size(75, 23);
            this.Load.TabIndex = 1;
            this.Load.Text = "Load";
            this.Load.UseVisualStyleBackColor = true;
            // 
            // Form6
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.Load);
            this.Controls.Add(this.SavedGun);
            this.Name = "Form6";
            this.Text = "Load Weapon";
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.Button SavedGun;
        private System.Windows.Forms.Button Load;
    }
}



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Form6 : Form
    {
        public Form6()
        {
            InitializeComponent();
        }
    }
}


namespace CustWeaps
{
    partial class Form7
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

      
        private void InitializeComponent()
        {
            this.Save = new System.Windows.Forms.Button();
            this.textBox1 = new System.Windows.Forms.TextBox();
            this.SuspendLayout();
            // 
            // Save
            // 
            this.Save.Location = new System.Drawing.Point(713, 415);
            this.Save.Name = "Save";
            this.Save.Size = new System.Drawing.Size(75, 23);
            this.Save.TabIndex = 2;
            this.Save.Text = "Save";
            this.Save.UseVisualStyleBackColor = true;
            this.Save.Click += new System.EventHandler(this.Save_Click);
            // 
            // textBox1
            // 
            this.textBox1.Location = new System.Drawing.Point(247, 176);
            this.textBox1.Name = "textBox1";
            this.textBox1.Size = new System.Drawing.Size(343, 20);
            this.textBox1.TabIndex = 4;
            // 
            // Form7
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.textBox1);
            this.Controls.Add(this.Save);
            this.Name = "Form7";
            this.Text = "Enter Weapon Name";
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion

     private System.Windows.Forms.Button Save;
        private System.Windows.Forms.TextBox textBox1;
    }

}



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Xml.Serialization;
using System.IO;
using System.Runtime.Serialization.Json;
using Newtonsoft.Json;
using System.Dynamic;

namespace CustWeaps
{
    public partial class Form7 : Form
    {
        public Form7()
        {
            InitializeComponent();
        }

        public void Save_Click(object sender, EventArgs e)
        {

            List<UserData> _data = new List<UserData>();
            _data.Add(new UserData()
            {
                WeaponName = "Weapon Name\n\n\n",


                TopPiece = "Top Piece\n",

                Reciver = "Reciver\n",

                Barrel = "Barrel\n",

                Stock = "Stock\n",

                Handguard = "Handguard\n\n",


                Optic = "Optic\n",

                Underbarrel = "Underbarrel\n",

                SideRails = "Side Rails\n",

                Muzzle = "Muzzle"


            });


            string json = JsonConvert.SerializeObject(_data.ToArray());


            System.IO.File.WriteAllText(@"C:\Users\s188041\source\repos\Weapon-Customizer\CustWeaps\bin\Debug\CustomGun.json", json);

            Hide();
            Form5 form5 = new Form5();
            form5.Show();
        }

       
    }

    public class UserData
    {
        public string WeaponName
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

    }

}



namespace CustWeaps
{
    partial class LMGs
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
            "HK 21 : 7.62x51mm",
            "HK 23 : 5.56x45mm",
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
            this.button1.Click += new System.EventHandler(this.button1_Click_1);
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





using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class LMGs : Form
    {
        public LMGs()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }

        public void button1_Click(object sender, EventArgs e)
        {

            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }

        private void button1_Click_1(object sender, EventArgs e)
        {
            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }
    }
}


using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Xml;

namespace CustWeaps
{
    static class Program
    {
       

        [STAThread]
        
        
        static void Main()
        {
            
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new BaseWeapon());
        }
    }
}



namespace CustWeaps
{
    partial class Revolvers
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Revolvers : Form
    {
        public Revolvers()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }
    }
}


namespace CustWeaps
{
    partial class SMGs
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
            this.comboBox1 = new System.Windows.Forms.ComboBox();
            this.button1 = new System.Windows.Forms.Button();
            this.SuspendLayout();
            // 
            // comboBox1
            // 
            this.comboBox1.FormattingEnabled = true;
            this.comboBox1.Items.AddRange(new object[] {
            "Uzi : 9x19mm",
            "Uzi : .45 ACP",
            "MP5 : 9x19mm",
            "Sterling : 9x19mm",
            "MAT-49 : 9x19mm",
            "Caral Gustav M/45 : 9x19mm",
            "Vigneron : 9x19mm",
            "KP-44 Suomi : 9x19mm",
            "FBP : 9x19mm",
            "Beretta 12 : 9x19mm",
            "AUG Para : 9x19mm",
            "Jatimatic : 9x19mm",
            "BXP : 9x19mm",
            "MPL : 9x19mm",
            "American 180 : .22 lr",
            "Z70 : 9x19mm",
            "Z70 : 9x23mm",
            "Z84 : 9x19mm",
            "Z84 : 9x23mm",
            "MAC-10 : .45 ACP",
            "MAC-10 : 9x19mm",
            "MAC-11 : .380 ACP",
            "Tec-9 : 9x19mm",
            "VZ-61 Skorpion : .32 ACP",
            "VZ-65 Skorpion : 9x18mm",
            "LF-57 : 9x19mm",
            "Calico M960 : 9x19mm",
            "C2 : 9x23mm",
            "PM-63 : 9x18mm",
            "Type 54 : 7.62x25mm",
            "Type 54 : 9x18mm",
            "M3 \"Grease Gun\" : .45 ACP",
            "M3 \"Grease Gun\" : 9x19mm",
            "PPS-43 : 7.62x25mm",
            "PPS-43 : 9x19mm",
            "MP40 : 9x19mm",
            "STEN : 9x19mm",
            "PPSh-41 : 7.62x25mm",
            "PPSh-41 : 9x19mm",
            "KP-31 Suomi : 9x19mm",
            "M1928 Thomson : .45 ACP",
            "M1 Thomson : .45 ACP",
            "MP28 : 9x19mm",
            "MP28 : 9x23mm",
            "MP28 : .45 ACP",
            "Owen : 9x19mm",
            "ZK-383 : 9x19mm",
            "Beretta 1938 : 9x19mm",
            "M1 : .30 Carbine",
            "M2 : .30 Carbine"});
            this.comboBox1.Location = new System.Drawing.Point(245, 190);
            this.comboBox1.Name = "comboBox1";
            this.comboBox1.Size = new System.Drawing.Size(322, 21);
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
            this.button1.Click += new System.EventHandler(this.button1_Click_1);
            // 
            // SMGs
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.button1);
            this.Controls.Add(this.comboBox1);
            this.Name = "SMGs";
            this.Text = "SMGs";
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.ComboBox comboBox1;
        private System.Windows.Forms.Button button1;
    }
}



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class SMGs : Form
    {
        public SMGs()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }

        public void button1_Click(object sender, EventArgs e)
        {

            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }

        private void button1_Click_1(object sender, EventArgs e)
        {
            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }
    }
}



namespace CustWeaps
{
    partial class Shotguns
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
            "Stevens 77E : 12 Gauge",
            "Remington 10 : 12 Gauge",
            "Remington 870 : 12 Gauge",
            "Mossberg 500 : 12 Gauge",
            "Beretta 1200FPT : 12 Gauge",
            "Ithaca 37 : 12 Gauge",
            "Franchi SPAS 12 : 12 Gauge",
            "Remington 1100 : 12 Gauge",
            "Auto 5 : 12 Gauge",
            "Benelli 121 : 12 Gauge",
            "S&W Super 12 : 12 Gauge",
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
            this.button1.Click += new System.EventHandler(this.button1_Click_1);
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



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class Shotguns : Form
    {
        public Shotguns()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }

        public void button1_Click(object sender, EventArgs e)
        {

            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }

        private void button1_Click_1(object sender, EventArgs e)
        {
            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }
    }
}



namespace CustWeaps
{
    partial class SniperRifles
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
            "Winchester 70 : 7mm08 ",
            "Winchester 70 : 6.5x55mm",
            "Winchester 70 :  7x57mm",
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
            "FRF2 : 7.62x51mm",
            "FRF2 : 7.5x54mm",
            "P&H M85 : 7.62x51mm",
            "SAKO TRG-21 : 7.62x51mm",
            "Steyr SSG 69 : 7.62x51mm",
            "Steyr SSG 69 : .243",
            "Steyr SSG 69 : .22-250",
            "Accuarcy International PM : 7.62x51mm",
            "Accuarcy International PM : .300 Win. Mag.",
            "SAKO TRG-41 : .338 Lapua Mag.",
            "SAKO TRG-41 : .300 Win. Mag.",
            "M21 : 7.62x51mm",
            "SVD : 7.62x54mmR",
            "SVD : 7.62x51mm",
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
            this.button1.Click += new System.EventHandler(this.button1_Click_1);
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


using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CustWeaps
{
    public partial class SniperRifles : Form
    {
        public SniperRifles()
        {
            InitializeComponent();
            int index = comboBox1.FindString(comboBox1.Text);
            comboBox1.SelectedIndex = index;

            if (comboBox1.SelectedIndex == -1)
            {
                button1.Enabled = false;
            }

        }

        public void button1_Click(object sender, EventArgs e)
        {

            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }

        private void button1_Click_1(object sender, EventArgs e)
        {
            Hide();
            Form2 form2 = new Form2();
            form2.Show();

        }
    }
}


