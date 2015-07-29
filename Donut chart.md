---
layout: page
title: "Donut Chart"
category: use
date: 2015-07-09 14:57:36
---


<!-- graph renders here -->
<div class="widget" id="donut_chart">
</div>
<!-- graph renders here -->

### Warming up

An HTML element (with height and width dimensions already defined) should be available in the DOM prior to the mdChart object initialization. This element wil serve as a placeholder for the graph.


```html
<div class="widget" id="donut_chart"></div>

```  


For every dataset X and Y axis data should be provided as an array. For time based graphs the array should contain timestamps in unix time with miliseconds.

```javascript
var visits_dates = [1433739600000, 1433826000000, 1433912400000, 1433998800000, 1434085200000]
var visits_values = [88834, 89022, 86962, 85430, 77869]
```
These values are *numbers*  

### Configuration
For this particular chart an object is needed to hold the information related to the X axis.

```javascript
var axisObject = {"times": visits_dates, "timelabels": "%b %d, %Y", };
```  

An object will be needed for every dataset in the graph.

For this particular type of chart the objects property are as follows

-	**Name:** Dataset's name, it will appear on tooltips and in Y axis.
-	**Color:** Lines belonging to the dataset are going to be painted this color.
-	**Values** Data *per se*

In our example this object would look as follows:

```javascript

var dataset = {
	"name": "Sesions",
	"color": "#2c3e50",
	"values": sesions_values
		// 
}; 


```  

### mdChart Initialization and Rendering



```javascript
	var g2 = new mdChart(document.getElementById("line_chart"), {
		width: 550,
		height: 250,
		xaxis: true,
		yaxis: true,
		css: 'graph',
		margins: {
			left: 50,
			top: 10,
			right:10,
			bottom:50
		},
	});
	// g3.addFunnel(funnelData,{});
	g2.setX(x2);
	
	g2.add('area',data1,{})
	g2.add('area',data2,{})
	// g2.add('line',data2,{})
	g2.render();
```
   
   



<script>
	
(function() {
		require(['mdChart'], function(mdChart) {

			
var g2 = new mdChart(document.getElementById('donut_chart'), {
			width: 1000,
			height: 500,
			css: 'graph',
			margins: {
				left: 50,
				top: 10,
				right:10,
				bottom:50
			},
			radius: 500,
			arcWidth: 25
		});

		var donutData = [{
				name: 'Benoit',
				count: 2500,
				color: "#65C5C3"
			}, {
				name: 'Gabe',
				count: 5890,
				color: "#795FA5"
			},
			{
				name: 'Jules',
				count: 2500,
				color: "#686D71",
			}, {
				name: 'Laura',
				count: 2500,
				color: "#3C88C6",
			}
		]

		var donutData2 = [{
				name: 'Ivan',
				count: 500,
				color: "#65C5C3"
			}, {
				name: 'Lalo',
				count: 890,
				color: "#795FA5"
			},
			{
				name: 'Yosafat',
				count: 500,
				color: "#686D71",
			}, {
				name: 'Francisco',
				count: 1500,
				color: "#3C88C6",
			}
		]

		g2.addDonut(donutData, {
			labels: ['aaa', 'bbb', 'cccc', 'ddd']
		});
		
		g2.render();

		
		
		

		});
	})();

</script>


