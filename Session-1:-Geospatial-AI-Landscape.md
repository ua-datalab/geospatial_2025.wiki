# The GeoAI Landscape - July 2025

<br/>
<br/>
<br/>
<br/>
<br/>

## AI Chatbot as an Advisor

* AI chatbots know a lot about software tools (e.g., ArgGIS Pro, QGIS) and can give you advice and tutorials to accomplish many tasks. 

* They know a lot about concepts in GIS, spatial data, and remote sensing and thus are a great tutor to understand most topics in geospatial 
    * The knowledge could be in the training or through a retrieval system 

* AI chatbots (ChatGPT, Gemini, Claude, Deepseek) are getting incredibly good at writing functional computer code for geospatial data analysis in many languages like Python, R, and javascript. Users copy the code and paste into scripts to run. 
    * this lowers barrier of entry for users to do custom workflows and analysis
    * this empowers analysts to do more sophisticated analysis quicker

<br/>
<br/>

## AI Chatbot as an Interface for Local Software

* We are plugging ALL of our existing software into Chatbots
* We now have an english interface to do all sorts of computing

* Writes and executes code on your desktop apps like QGIS
* MCP for PostGIS

<img width="400" alt="Screenshot 2025-06-29 at 12 37 45 PM" src="https://github.com/user-attachments/assets/8d502d59-045d-4db0-8406-510b41e741a0" />

<br/>

<img width="400" alt="Screenshot 2025-06-29 at 12 39 58 PM" src="https://github.com/user-attachments/assets/c21fcdf3-7430-4f44-9498-b3d94c6e7008" />

<br/>

<img src="https://github.com/user-attachments/assets/97df5a29-4ce6-4fbd-9bcb-b9ff0c251423" alt="python_auto" width="400">

<br/>

<img width="591" alt="Screenshot 2025-06-29 at 12 41 29 PM" src="https://github.com/user-attachments/assets/64bb3eec-939c-43f3-9c09-432c92ed1114" />


## Autonomous AI Agents

![autonomy_dial](https://github.com/user-attachments/assets/1378d27f-6336-488d-a8ed-2a23a80450f2)


![west_world](https://github.com/user-attachments/assets/bc99a647-aefa-47b9-826e-244d75b41209)


### QGIS with Claude

https://github.com/jjsantos01/qgis_mcp

<img width="458" alt="Screenshot 2025-06-29 at 1 07 40 PM" src="https://github.com/user-attachments/assets/518e12e3-a872-4601-90b5-1cb04e7a1030" />
<img width="1009" alt="Screenshot 2025-06-29 at 1 09 30 PM" src="https://github.com/user-attachments/assets/cb30b0a4-c862-4128-9d98-10cfb6d44df5" />

#### System Prompt
Connect to qgis and help me with some geographic analysis. As we proceed, please follow my instructions precisely and do not execute any code and analysis without my express permission. I'm going to explain the task I want completed, you will NOT launch into code execution until you have reasoned through the steps required to complete the task and summarized them for me. It's important to understand before doing and keeping me in the loop before any action. When I give you permission to proceed with the code generation and execution, you will write a summary report for me that includes the final successful code. I want to keep that code for future use.
Please ping qgis

Your working directory for this project is /Users/jgillan/Documents/qgis_mcp


### Agentic Google Earth & Earth Engine
<img width="913" alt="Screenshot 2025-06-29 at 1 20 38 PM" src="https://github.com/user-attachments/assets/f8be8484-1f1c-4096-8d90-e4791584195b" />

https://www.google.com/earth/about/gemini/?utm_source=blog&utm_medium=research&utm_campaign=ewg-exp-25#signup


![earth_engine_logo](https://github.com/user-attachments/assets/6b1ee172-09b3-464f-b166-e89e4f428af3)



### Claude Code & OpenAI Codex CLI



## AI Image Analysis

### Machine Learning Workflow
### Can the ML Workflow be Automated?

### Foundation Models

### Text Prompt Image Analysis

<img width="1006" alt="Screenshot 2025-06-29 at 1 40 35 PM" src="https://github.com/user-attachments/assets/637fc630-23bf-4004-b3a7-aec10cc6a60b" />

<img width="972" alt="Screenshot 2025-06-29 at 1 41 42 PM" src="https://github.com/user-attachments/assets/9681bc34-23ec-460c-a8f3-4bb09da3a7e2" />


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course.png" width=400>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course_trees.png" width=400>

_The images above show a drone image of a golf course and the DeepForest pre-trained model applied to detect trees._

A convolutional neural network can be trained to identify objects in an image analogously to how humans can identify objects. For example, look at the aerial images of tree species above. The human brain can easily tell that these are probably 3 distinct tree species (from left to right: ponderosa pine, mesquite, willow). We can look at features such as crown shape and leaf architecture to help us identify a tree. For a computer, however, this is very challenging. 

Traditional image analysis approaches such as looking at color values of individual pixels or grouping adjacent pixels based on similar values (i.e., objects), will both likely to fail at the task of identifying trees in high-resolution images. 

Please watch these VERY useful videos to understand how Convolutional Neural Networks operate:

* [What are Convolutional Neural Networks (CNNs)?](https://www.youtube.com/watch?v=QzY57FaENXg) from IBM Technology

* [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) from 3Blue1Brown

* [How Convolutional Neural Networks Work](https://www.youtube.com/watch?v=FmpDIaiMIeA) from Brandon Rohrer

* [Convolutional Neural Networks Explained (CNN Visualized)](https://www.youtube.com/watch?v=pj9-rr1wDhM) from Futurology 

<br/>
CNN models can take a few different approaches to image classification. Deepforest specifically carries out object detection. 
<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/class_approaches.png" width=600>


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels.png" width=500>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels2.png" width=500>


<img src="https://i.imgur.com/4Q2qpMA.gif" width=600>