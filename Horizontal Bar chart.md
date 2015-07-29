---
layout: page
title: "Horizontal Bar"
category: use
date: 2015-07-09 14:55:36
---


<!-- graph renders here -->
<div class="widget" id="hBar_chart">
</div>
<!-- graph renders here -->

### Warming up

An HTML element (with height and width dimensions already defined) should be available in the DOM prior to the mdChart object initialization. This element wil serve as a placeholder for the graph.


```html
<div class="widget" id="hBar_chart"></div>

```  


For every dataset X and Y axis data should be provided as an array. For time based graphs the array should contain timestamps in unix time with miliseconds.

```javascript
var visits_dates = [1433739600000, 1433826000000, 1433912400000, 1433998800000, 1434085200000]
var visits_values = [88834, 89022, 86962, 85430, 77869]
```
These values are *numbers*  

### Configuration

Every dataset is represented as an array of objects and every object representing a datapoint contain the following properties:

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



```javascript
	var g2 = new mdChart(document.getElementById("hBar_chart"), {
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

			// HORIZONTAL BAR CHART
			var dataset = [ {name: "Canada",  count: 59, 	fIdx: 0},
							{name: "Mexico", color: "#1673d5", count: 46, 	fIdx: 0},
							{name: "Costa Rica", color: '#f39c12', count: 05,  	fIdx: 0},
							{name: "Belize", color: '#2980b9', count: 01,  	fIdx: 0},
							{name: "Chile", color: "#1673d5", count: 10, 	fIdx: 0},
							{name: "US", color: '#c0392b', count: 200, 	fIdx: 0} ];

			 

			var mdObject = new mdChart(document.getElementById("hBar_chart"), {
				width: 550,
				height: 250,
				xaxis: true,
				yaxis: true,
				css: 'graphz',
				margins: {
					left: 50,
					top: 10,
					right:10,
					bottom:50
				},
			});
			mdObject.add('hBar',dataset,{})
			mdObject.render();


		});
	})();

</script>

