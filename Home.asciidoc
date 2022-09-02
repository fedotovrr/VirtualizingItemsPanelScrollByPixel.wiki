# Link
[NuGet](https://www.nuget.org/packages/VirtualizingItemsPanelScrollByPixel)

# Code
[source,C#]
----
    public partial class Window1 : Window
    {
        public Window1()
        {
            InitializeComponent();
            DataContext = new Model() { Text = "Sample", Items = Enumerable.Range(0, 100).Select((x, i) => new Model.Item() { Text = i.ToString() }).ToList() };
        }

        public class Model
        { 
            public string Text { get; set; }

            public List<Item> Items { get; set; } = new List<Item>();


            public class Item
            {
                private DateTime _date = new DateTime();
                public string Date { get => _date.ToString(); set => _date = DateTime.Parse(value); }
                public string Text { get; set; }
            }
        }
    }
----