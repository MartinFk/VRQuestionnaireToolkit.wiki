## Questiontypes

The VRQuestionnaireToolkit currently supports six different question types.


<table>
	<tr>
		<th>
			Question Type
		</th>
		<th>
			JSON Format
		</th>
	</tr>
	<tr>
		<td>
      		<h2>StartPage</h2>
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/StartPage.png">
			</pre>
		</td>
		<td>
			<pre>
{
    "qTitle":"Example Questionnaire",
    "qInstructions":"Please answer all questions....",
    "qId":"exampleQuestionnaire"
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
		<h2>Radio</h2>
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/Radio.png">
			</pre>
   <h3>Description</h3>
   <ul>
	 <li>Up to three radio questions per page</li>
	 <li>Individually configurable from 3- to 7-point Likert-type scales</li>
			</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_1",
   "qType":"radio",
   "qInstructions":"Choose multiple options",
   "qData":[
      {
         "qId":"q1",
         "qText":"UIST is an amazing conference",
         "qMandatory":"false",
         "qOptions":[
            "",
            "Strongly Disagree",
            "Disagree",
            "Neutral",
            "Agree",
            "Strongly Agree",
            ""
         ]
      }
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	        <h2>RadioGrid</h2>      
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/5-PointGrid.png">
			</pre>
			   <h3>Description</h3>
 	<ul>
	 <li>One radio grid question per page</li>
	 <li>5- or 7-point Likert-type scale</li>
	 <li>Supports up to 4 conditions</li>
			</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_2",
   "qType":"radioGrid",
   "qInstructions":"Choose one option for each condition",
   "qOptions":[
      "",
      "Strongly Disagree",
      "Disagree",
      "Neutral",
      "Agree",
      "Strongly Agree",
      ""
   ],
   "qConditions":[
      {
         "qId":"c1",
         "qText":"Hololens"
      },
      {
         "qId":"c2",
         "qText":"Oculus Rift"
      },
      {
         "qId":"c3",
         "qText":"Vive"
      },
      {
         "qId":"c4",
         "qText":"Magic Leap"
      }
   ],
   "qData":[
      {
         "qId":"q1",
         "qText":"The system was easy to use",
         "qMandatory":"true"
      }
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	        <h2>Checkbox</h2>      
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/checkbox.png">
			</pre>
	<h3>Description</h3>
 	<ul>
	 <li>One checkbox question per page</li>
	 <li>Supports up to 7 answers</li>
	</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_3",
   "qType":"checkbox",
   "qInstructions":"Choose all options that apply",
   "qOptions":[
      "It's too expensive",
      "The technology isn't that good yet ",
      "There is not enough content and/or games ",
      "I don't like wearing the headset ",
      "The experience isn't immersive enough",
      "The experience isn't better than traditional gaming"
   ],
   "qData":[
      {
         "qId":"q1",
         "qText":" If you don’t use VR frequently...",
         "qMandatory":"true"
      }
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	       <h2>LinearSlider</h2>      
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/slider-even-odd.png">
			</pre>
	<h3>Description</h3>
 	<ul>
	 <li>Up to three individual sliders per page</li>
	 <li>Between three and 21 tick marks</li>
	 <li>Even number of tick marks: Start value (qMin) is pre-selected</li>
	 <li>Odd number of tick marks: Middle value is pre-selected</li>
	 <li>Note: Start value qMin = 0 required</li>
	</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_4",
   "qType":"linearSlider",
   "qInstructions":"Choose the most suitable position",
   "qData":[
      {
         "qId":"s1",
         "qText":"Temporal Demand: How hurried or rushed...",
         "qMin":"0",
         "qMinLabel":"Low",
         "qMax":"3",
         "qMaxLabel":"High"
      },
      ...
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	        <h2>LinearGrid</h2>
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/lineargrid.png">
			</pre>
		<h3>Description</h3>
 	<ul>
	 <li>A variation of the LinearSlider question type specifically developed to support NASA TLX</li>
	 <li>Should not be used for anything else</li>
	</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_5",
   "qType":"linearGrid",
   "qInstructions":"Please rate all measures by clicking...",
   "qData":[
      {
         "qId":"s1",
         "qText":"Mental Demand: How mentally demanding...",
         "qMandatory":"true",
         "qMin":"0",
         "qMinLabel":"Low",
         "qMax":"20",
         "qMaxLabel":"High"
      },
      ...
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	       <h2>Dropdown</h2>
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/dropdown.png">
			</pre>
	   <h3>Description</h3>
   	<ul>
	 <li>Up to three dropdown questions per page</li>
	 <li>Start value = qOptions[0]</li>
	</ul>
		</td>
		<td>
			<pre>
{
   "pId":"page_6",
   "qType":"dropdown",
   "qInstructions":"Please select the correct answer",
   "qData":[
      {
         "qId":"d1",
         "qText":"Demanding",
         "qOptions":[
            "Yes",
            "Average",
            "No"
         ]
      },
      ...
   ]
}
			</pre>
		</td>
	</tr>
	<tr>
		<td>
	       <h2>FinalPage</h2>
			<pre>
<img src="http://martinfeick.com/wp-content/uploads/2020/07/LastPage.png">
			</pre>
		</td>
		<td>
			<pre>
{
   "qMessage":"You have completed the questionnaire",
   "qAcknowledgments":"Thank you very much..."
}
			</pre>
		</td>
	</tr>
</table>
