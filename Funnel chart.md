---
layout: page
title: "Funnel Chart"
category: use
date: 2015-07-09 14:56:36
---


<!-- graph renders here -->
<div class="widget" id="funnel_chart">
</div>
<!-- graph renders here -->

### Warming up

An HTML element (with height and width dimensions already defined) should be available in the DOM prior to the mdChart object initialization. This element wil serve as a placeholder for the graph.


```html
<div class="widget" id="funnel_chart"></div>

```  

### Configuration

The funnel chart shows change over time. The first element is the starting point and is always **100%** and following datapoints represent change over time.  
Every dataset should be represented as an array of objects and every object representing a datapoint should contain the following:

-	**Name:** Datapoint's name, it will appear on Y axis.
-	**Color:** Path's belonging to the datapoint are going to be filled with this color.
-	**Count** Numerical value (<strong><code>isNaN()</code></strong> returns false to it.)   

In our example <code>dataset</code> variable would look as follows:  

```javascript
var dataset = [{
				name:"impressions",
				count: 200,
				color:"#3D226D"
			},{
				name:"clicks",
				count: 400,
				color:"#5E32AC"
			},{
				name:"leads",
				count: 20,
				color:"#8043EF"
			},{
				name:"purchase",
				count: 16,
				color:"#9865F4"
			}];
```  

### mdChart Initialization and Rendering


**mdChart** constructor is invoked with 2 objects passed as arguments, the first argument is the element to place the graph in, the second are the options on how the graph should be rendered.

```javascript
	var mdObject = new mdChart(document.getElementById("funnel_chart"), {
		width: 550,
		height: 250,
		xaxis: true,
		yaxis: true,
		css: 'graphz',
		margins: {
			left: 0,
			top: 10,
			right:10,
			bottom:50
		},
	});
```  

Method **add()** will be invoked with two parameters, the type of chart and the <code>dataset</code> variable we previously defined:

```javascript
	mdChartObject.add('funnels',dataset,{});
```  

Finally will invoke the render method and the graph will be drawn.

```javascript
	mdChartObject.render();
```
   
   



<script>
	
(function() {
		require(['mdChart'], function(mdChart) {

			// FUNNEL CHART

			var dataset = [{
				name:"impressions",
				count: 200,
				color:"#3D226D"
			},{
				name:"clicks",
				count: 80,
				color:"#5E32AC"
			},{
				name:"leads",
				count: 20,
				color:"#8043EF"
			},{
				name:"purchase",
				count: 16,
				color:"#9865F4"
			}];

			var mdObject = new mdChart(document.getElementById("funnel_chart"), {
				width: 550,
				height: 250,
				xaxis: true,
				yaxis: true,
				css: 'graphz',
				margins: {
					left: 0,
					top: 10,
					right:10,
					bottom:50
				},
			});
			mdObject.add('funnels',dataset,{})
			mdObject.render();


		});
	})();

</script>

