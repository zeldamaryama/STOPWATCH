# STOPWATCH
namespace stopwatch_uh
{
    public partial class Form1 : Form
    {
        int centiseconds = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void btnreset_Click(object sender, EventArgs e)
        {
            timer1.Stop();
            centiseconds = 0;
            lbltime.Text = "00:00:00.00";
            ListBoxLaps.Items.Clear();
        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            centiseconds++;

            int hours = centiseconds / 360000;
            int minutes = (centiseconds / 6000) % 60;
            int seconds = (centiseconds / 100) % 60;
            int centis = centiseconds % 100;

            lbltime.Text = $"{hours:00}:{minutes:00}:{seconds:00}.{centis:00}";

        }

        private void btnstart_Click(object sender, EventArgs e)
        {
            timer1.Start();
        }

        private void btnpause_Click(object sender, EventArgs e)
        {
            timer1.Stop();
        }

        private void btnexit_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        private void btnlapstime_Click(object sender, EventArgs e)
        {
            ListBoxLaps.Items.Add(lbltime.Text);
        }
    }
}
