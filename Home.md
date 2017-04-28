using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.IO;

namespace TestFileAndDirectory
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
        private void button2_Click(object sender, EventArgs e)
        {
            label2.Visible = true;
            string directoryName;
            string[] listOfFiles;
            directoryName = textBox1.Text;
            if (Directory.Exists(directoryName))
            {
                listOfFiles = Directory.GetFiles(directoryName);
                for(int i = 0; i < listOfFiles.Length; i++)
                {
                    label2.Text = listOfFiles[i];
                }
            }
            else
            {
                label2.Text = "Directory does not exist";
            }
        }
    }
}
