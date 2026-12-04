# How to Customize the Axis Label Format Based on Culture in Blazor Chart

## Overview

This sample demonstrates how to format chart axis labels according to the application's active culture settings in Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation uses application localization together with chart axis formatting so that numeric values are displayed using culture-specific currency symbols and formatting rules.

In the sample, the application is configured to use the `en-IE` culture and the chart's primary Y-axis is formatted as currency. This approach ensures that chart data is presented consistently with the regional settings expected by users.

## Features

- **Culture-based axis label formatting** - Demonstrates how to customize axis labels according to the selected culture or locale.
- **Localized number formatting** - Displays numeric values using culture-specific number separators, decimal formats, and digit grouping conventions.
- **Regional data presentation** - Adapts chart axis labels to match regional formatting standards for improved user familiarity.
- **Dynamic culture switching** - Supports updating axis label formats automatically when the application's culture setting changes.
- **Enhanced user experience** - Presents data in a format that users can easily understand based on their language and region.
- **Globalization support** - Showcases how to build culture-aware charts for multilingual and international applications.
- **Custom axis label rendering** - Demonstrates applying formatting logic to axis labels based on culture-specific requirements.
- **Improved data readability** - Reduces confusion by displaying values using locally recognized formats.
- **Syncfusion Chart integration** - Showcases localization and axis label formatting capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Culture.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Culture.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

The following code example demonstrates how to format axis label to currency by using [LabelFormat](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartAxis.html#Syncfusion_Blazor_Charts_ChartAxis_LabelFormat) property.

**Home.razor**

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Sales Comparison">

    <ChartPrimaryYAxis LabelFormat="c" Minimum="0"/>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@Data" XName="X" YName="Y" Type="ChartSeriesType.Spline"/>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public double X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> Data = new List<ChartData>
    {
        new ChartData{ X= 10, Y=7000 },
        new ChartData{ X= 20, Y= 1000 },
        new ChartData{ X= 30, Y= 12000 },
        new ChartData{ X= 40, Y= 14000 },
        new ChartData{ X= 50, Y= 11000 },
        new ChartData{ X= 60, Y= 5000 },
        new ChartData{ X= 70, Y= 7300 },
        new ChartData{ X= 80, Y= 9000 },
        new ChartData{ X= 90, Y= 12000 },
        new ChartData{ X= 100, Y= 14000 },
        new ChartData{ X= 110, Y= 11000 },
        new ChartData{ X= 120, Y= 5000 }
    };
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![](culture.png)

## Conclusion

We hope you enjoyed learning how to customize axis label format based on culture in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!
