# firstproject
**Descriptions
**This is my first calculator app using C# .NET Framework.


using System.Data;
namespace Calculator
{
    public partial class Form1: Form
    {
        private string currentCalculation = "";
        public Form1()
        {
            InitializeComponent();
        }

        private void button3_Click(object sender, EventArgs e)
        {

        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }
        //1 Function
        private void button_click(object sender, EventArgs e)
        {
            currentCalculation += (sender as Button).Text;
            txtOutput.Text = currentCalculation;
                

        }
        //2nd Function
        private void button_Equals_click(object sender, EventArgs e)
        {
            string formattedCalculation = currentCalculation.ToString();
            try
            {
                txtOutput.Text = new DataTable().Compute(formattedCalculation, null).ToString();
                currentCalculation = txtOutput.Text;
            }
            catch(Exception)
            { 
            txtOutput.Text = "ERROR";
            currentCalculation = "";
                    }
        }
        //3rd Function
        private void button_clear_click(object sender, EventArgs e)
        {
            txtOutput.Text = "0";
            currentCalculation = "";
        }
    //4th Function
    private void button_clearEntery_click(object sender, EventArgs e)
        {
            if (currentCalculation.Length > 0)
            {
                currentCalculation = currentCalculation.Remove(currentCalculation.Length -1, 1);
            }
            txtOutput.Text = currentCalculation;
        }

    }

}
