---
title: "Assignment 4 Prompt Cartography and Spatial Humanities"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - Assignments
  - metadata
  - LLMs
  - F26 
  - spatial
  - geoAI
---

# Guidelines for the Assignment (Final): 

## The Assignment

The "Prompt Cartography and Spatial Humanities" Assignment is an assignment in one step. It builds upon the work we have done in class all semester, but particularly since 12 Nov. You will work with GeoNames data as in Assignment 1 (A1), to **design** a different kind of map using the LLM(s) of your choice. This exercise focuses on the contextual knowledge that informs prompting, and as such doing background research will be an important first step. 

- **Format**: Individual or pairs (maximum 2 people)
- **Length**: Approximately 1500-2000 words (about an 8-minute read).
- **Due Date**: Wednesday, 16 December 2026, 5:00pm. Since I have to complete the grades quickly there can be no extensions. 
- **Medium**: a post in Github pages, with screenshots and interactive maps 
- **Credit**: If you have only completed two assignments so far, this exercise will count as the third required one, that is, 30%. If you have completed three assignments, this assignment can replace one of the others if the grade is signicantly  higher, or count for up to 5 points of extra credit on the semester's grade. 

If you work in pairs, it can be written together, but should be posted on each of the team member's course site. 

**Background** 

In Assignment 1, we created an interactive visualization in three layers of three different features in GeoNames data for the country of your choice. 

In this optional Assignment, number 4, you will focus on identifying some kind of pattern in the GeoNames data dump for a country of your choice (or for a few countries that sit right next to each other). One possible approach would be linguistic or toponymic patterns in placenames since there are so many names, but you can also focus on any element of the data you wish. You could also focus on linguistic patterns combined with another feature of the data, such as elevation or population. You will design a web map and visualize it along with any design features you find helpful. 

NB: If you choose to use data other than the GeoNames data dump, please clear it with your instructor before beginning. You should do all of the steps of the assignment with your own data, and in addition, contextualize the scenario for a general reader. 

Below is a **draft** map of India in which places containing specific patterns are used. It is based on a map I created during a spatial humanities seminar at IIT Delhi in January 2026. It communicates how certain placenames contain features pointing to language, religion and culture. 

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/maps/india_toponymic_suffixes.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>

Or there is the following draft map for the UAE shows how certain places use Gulf and Bedouin topographic categories, using words like "Tawi", "Sayh", and "Khor". It has a slider separating the water lexicon and landform lexicon. 

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/maps/uae_topographic_lexicon_swipe_map.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>

Both maps are designed to be seen on a laptop screen, and both have important flaws. Using the github URL for these maps, you can ask your favorite LLM how they might not communicate optimally (suggestion: responsive design, visual clarity, searchability, popup information, UI, etc.). Ask a second LLM and compare the advice.

I have intentionally **not** shared my prompts for creating these maps. 

**Main Elements of the Assignment**

In this assignment, you will work with the GeoNames data dump for the country/ies of your choice. It can be another one than what you worked on in A1. You will create a map via prompts instead of using scripts in R, and your prompts should focus on data enrichment and map design.

The assignment has six main elements: (1) doing the pre-exercise readings and research, (2) choosing a country (or up to three limitrophe states, that is, border sharing countries), (3) exploring the coverage of the data, (4) using directive prompts to design a map in leaflet, (5) tweaking your prompt for clarity and communication until you are satisfied with your map (6) discussion of both process and product using any of the pre-readings or other readings from the course.

**Step 1**: Choose your country. Do not use more than three countries. 

**Step 2**: Pre-exercise readings

- Find and skim a few articles related to toponymy or place names in your country/ies of choice. What kinds of characteristics of place names do you find interesting? Do they come from different languages? different historical moments in time?
- Explore some resources about the Leaflet package. What kinds of elements of [map design](https://webgis-book.gishub.org/book/chapter09.html) do you find interesting (layers, marker clustering, heatmaps, slider filtering, hexbin aggregation, etc.)? Which ones might help the visual display of your data?
- Read chs 1-2 of _Prompt Cartography_, "From Web Cartographer to Prompt Cartography Director" and "Learning to Speak via Prompt". 
- Reviewing the advice of Ghandi's "Agentic Coding for GIS".

**Step 3**: Exploring the data. 

For this you could use the first notebook, or kepler.gl. This initial exploration is to designed to give you an idea of the full extent of the data. You may even use the LLM to explore the data, but your prior contextualization through research will be essential for directing such brainstorming and analysis. Be sure that you cite any resources you uncover while working on this step.

**Step 4**: Prompting

Muehlenhaus writes that prompting literacy is "about learning how to express design intent precisely enough that it can be delegated without being distorted" (25). So before you begin "blind" prompting as in the cases of India and the UAE above, think about all the pieces of the design of your maps you want to implement. This focus on design is very important for this exercise, and it will be useful to keep the questions of critical data studies in mind as you design it. 

A scaffolded (but incomplete) starter prompt might look like this:

> Act as a spatial humanities developer and web cartographer. I want to build a self-contained html web map using leaflet.js using a subset of GeoNames data ... You will handle parsing the data ... , filtering according to the criteria ..., cartographic and UI design including basemap, interactive controls and responsiveness ...

Based on your desired features (such as linguistic elements in the placenames), you will design your prompt to filter these and represent the different categories in whatever visual way makes the most sense to you. Here leaning into elements of the map design you researched will be important. 

**Step 5**: Reprompting & Tweaking

It is unlikely that you will get it right the very first time. In your writeup of the assignment, use code blocks (as I have above) to share the step-wise prompting that you used, along with explanations of why you changed them the way you did. 

Here are some design principles that you might use in this step that might make a difference. If they do, discuss them in your assignment. 

| # | Principle | Definition |
| --- | --- | --- |
| 1 | **Visual Hierarchy** | Make the most important data pop with bright colors while keeping background and labels muted. |
| 2 | **Overview First, Details on Demand** | Show the big picture when zoomed out, and reveal labels, stats, or pop-ups only when zoomed in or clicked. |
| 3 | **Scale-Dependent Generalization** | Automatically simplify shapes and hide minor features as you zoom out so the map never looks cluttered. |
| 4 | **Legibility and Contrast** | Use readable font sizes, text halos, and high-contrast colors that stay sharp on any screen or terrain. |
| 5 | **Responsive and Touch-Friendly Interaction** | Design buttons, gestures, and layouts to work smoothly with a mouse, a trackpad and a phone thumb. |
| 6 | **Accessibility and Colorblind Safety** | Pair colorblind-friendly palettes with icons, patterns, and labels so everyone can read the map. |
| 7 | **Spatial Context and Orientation** | Include scale bars, minimaps, or key landmarks so users always know where they are looking and how big the area is. |
| 8 | **Smart Clustering and Aggregation** | Group overlapping pins into numbered bubbles or heatmaps when zoomed out so nearby markers do not form an unreadable blob. |
| 9 | **Clear Symbology and Self-Explanatory Legends** | Use intuitive icons, proportional sizes, and a clean legend so anyone can decode the map without guessing. |
| 10 | **Intuitive Filtering and Search** | Let users filter by category or search for specific places instead of forcing them to pan around endlessly. |

**Step 6**: Reflection

The last step is reflecting on the entire process, what kind of interactive web object were you able to create from your source, how it might be interesting to someone interested in the geographic dimension of the humanities. Do not include only your successes, but also the challenges of the process. 

## Guiding questions for this assignment:

You do not need to answer all of these questions; instead, use them to think through the assignment. 

- How well do you know this country? 
- When you mapped the data, did you see any interesting or surprising patterns? Were there areas of concentration of points? Did mapping lead to any visible clusters? 
- What kinds of features did you learn about typical of this place?
- How did any suggestions about relevant features in the dataset given by the LLM match (or not match) your research?
- How much of your work do you feel you outsourced to a machine?
- What kind of human judgment remains in an assignment such as this one?  
- How did you create prompt(s) for ChatGPT, Gemini, Mistral or other tool to automate the creation and revision of maps? What kind of "engineering" did you have to do to get better results with the prompts?
- Did diagnosing issues in the India or UAE maps help you understand issues in yours? If so, how?
- Do you agree with Muehlenhaus that anticipating the audience for a given map is a key design principle? Why? 
- How did you use detail level, labels and icons, buttons and filters, the screen and settings?
- Did the LLM(s) you use bring other knowledge of the country to the process? What knowledge? How were you able to tell? 
- Can you think of any specific disadvantages of using this "prompt cartographic" method?
- How much (or how little) freedom did prompting give you compared to the RMarkdown notebooks we used earlier in the course?
- If you were going to add a dataset other than GeoNames about the topic of your choice? What would it be? 
- How does the way you filtered the data to reveal some of its features affect how it might be understood (you could refer back to any of the readings, perhaps Kitchin and Lauriault)? 
