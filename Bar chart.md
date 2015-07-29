---
layout: page
title: "Bar Chart"
category: use
date: 2015-07-09 14:58:36
---


<!-- graph renders here -->
<div class="widget" id="bar_chart">
</div>
<!-- graph renders here -->

### Warming up

An HTML element (with height and width dimensions already defined) should be available in the DOM prior to the mdChart object initialization. This element wil serve as a placeholder for the graph.


```html
<div class="widget" id="bar_chart"></div>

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
	"color": "#8e44ad",
	"values": sesions_values
		// 
}; 


```  

### mdChart Initialization and Rendering


**mdChart** constructor is invoked with 2 objects passed as arguments, the first argument is the element to place the graph in, the second are the options on how the graph should be rendered.

```javascript
	var mdChartObject = new mdChart(document.getElementById("bar_chart"), {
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
```  

**setX** method will be then invoked with the <code>axisObject</code> variable we previously defined as only parameter, also method **add** will be invoked with two parameters, the tyoe of chart and the <code>dataset</code> variable we previously defined:

```javascript
	mdChartObject.setX(axisObject);
	mdChartObject.add('bar',dataset,{});
```  

Finally will invoke the render method and the graph will be drawn.

```javascript
	mdChartObject.render();
```
   
   



<script>
	
(function() {
		require(['mdChart'], function(mdChart) {

			// LINE CHART

			var professions_peor_pagadas_en_mexico = [
				{lugar: 3, nombre:'Enfermera', wage:4000},
				{lugar: 1, nombre:'Lic. Turismo', wage:3000},
				{lugar: 2, nombre:'Nutriólogo', wage:3500},
				{lugar: 4, nombre:'Músico', wage:5000},
				{lugar: 5, nombre:'Historiador', wage:6000},
				{lugar: 6, nombre:'Diseñador Gráfico', wage:7000}
			];

			professions = [];
			wages = [];

			for (var i = 0; i < Object.keys(professions_peor_pagadas_en_mexico).length; i++) {
				professions.push(professions_peor_pagadas_en_mexico[i].nombre);
				wages.push(professions_peor_pagadas_en_mexico[i].wage);

			};


			var sesions_values = [99489, null, 97357, 95790, 88051, 65488, 59367, 104990, 97703, 96126, 93027, 82993, 60970, 49195, 98533, 96385, 92350, 87180, 80896, 60776, 54146, 96589, 93322, 95088, 91129, 84987, 63255, 57561, 101677, 96411];
			var sesions_dates = [1433739600000, 1433826000000, 1433912400000, 1433998800000, 1434085200000, 1434171600000, 1434258000000, 1434344400000, 1434430800000, 1434517200000, 1434603600000, 1434690000000, 1434776400000, 1434862800000, 1434949200000, 1435035600000, 1435122000000, 1435208400000, 1435294800000, 1435381200000, 1435467600000, 1435554000000, 1435640400000, 1435726800000, 1435813200000, 1435899600000, 1435986000000, 1436072400000, 1436158800000, 1436245200000];

			var dataset = {
				"name": "Sessions",
				"color": "#8e44ad",
				"values": wages
					// 
			}; 

			var axisObject = {
				'abscisas': professions
				

			};

			var mdChartObject = new mdChart(document.getElementById("bar_chart"), {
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
			mdChartObject.setX(axisObject);
			mdChartObject.add('bar',dataset,{})
			mdChartObject.render();


		});
	})();

</script>


