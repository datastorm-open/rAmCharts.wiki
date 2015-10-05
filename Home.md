Welcome to the rAmCharts wiki!

The type of the chart is determined with the call constructor. The argument to pass will depend on the chart type. For instance, the previous chart can be convert in a serial one. By default it will result in a line chart:

```{r, message=FALSE}
library(rAmCharts)
data("data_gdp")
pipeR::pipeline(
  amSerialChart(dataProvider = data_gdp, startDuration = 0, categoryField = 'country'),
  addGraph(valueField = 'gdp'),
  plot(height = "250")
)
```