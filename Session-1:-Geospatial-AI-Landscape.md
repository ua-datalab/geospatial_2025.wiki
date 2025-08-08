**Artificial Intelligence is reshaping our interaction with geographic data.** This workshop session aims to give a broad overview of recent developments in GeoAI. For organizational sake, the content will partitioned into a few topics. 


_**Topics**_
1. Large Language Models (LLMs) 

2. Imagery Analysis

3. Merging of Computer Vision and LLMs





<br/>
<br/>
<br/>
<br/>
<br/>

# Topic 1. LLMs

Large language model (LLM) chatbots have fundamentally changed how we humans are going to interact with computer going forward, this includes working with geospatial data. Trained on internet-scale information, they contain a vast depth and breadth of geographic knowledge. 

Current LLMs include OpenAI's ChatGPT, Athropic's Claude, Google's Gemini, Meta's Llama, XAI's Grok, and Deepseek 

<br/>

<img width="400" alt="Screenshot 2025-06-29 at 12 37 45 PM" src="https://github.com/user-attachments/assets/8d502d59-045d-4db0-8406-510b41e741a0" />

<br/>
<br/>
<br/>

## AI Chatbot as a Geospatial Advisor
In the simplest modality, we ask the AI questions (prompting) and receive a response. AI chatbots have a lot of geographic knowledge baked into their training.

<img width="150" alt="no_autonomy" src="https://github.com/user-attachments/assets/b37d0ef9-855d-4efd-ad26-d13778b560f7" />

<br/>
<br/>

* They know the distance between Phoenix and Tucson is ~110 miles
* They know the coordinates of Tucson (lat: 32.2226° N, lon: -110.9747° W)
* They know a lot about concepts in GIS, spatial data, and remote sensing and thus are a great tutor to understand most topics in geospatial  
* They know a lot about software tools (e.g., ArgGIS Pro, QGIS, GDAL, etc) and can give you advice and tutorials to accomplish many tasks 

<br/>

### AI chatbots can write functional code for geospatial data analysis 
* They can generate code in languages like Python, R, javascript, and shell 
* Users copy the code and paste into scripts to run 
* Lowers barrier of entry for users to do custom workflows and analysis
* Empowers analysts to do more sophisticated analysis quicker
* Supercharges automation 

<br/>

<img width="400" alt="Screenshot 2025-06-29 at 12 39 58 PM" src="https://github.com/user-attachments/assets/c21fcdf3-7430-4f44-9498-b3d94c6e7008" />

<br/>

<img src="https://github.com/user-attachments/assets/97df5a29-4ce6-4fbd-9bcb-b9ff0c251423" alt="python_auto" width="400">

<br/>
<br/>
<br/>

### Chatbot Information Retrieval

To expand their knowledge, AI Chatbots can be given information sources such as the internet, data APIs, and documents.

<img width="150" alt="low_autonomy" src="https://github.com/user-attachments/assets/9ddb0d98-2aab-4d9c-862e-bc15063b5215" />

* [OpenStreetMap Queries using ChatGPT](https://chatgpt.com/g/g-Emy7pH8oc-openstreetmap-query)
* [NotebookLM](https://notebooklm.google.com/) for information retrieval in documents 
* [Natural Language Query of SpatioTemporal Asset Catalog(STAC)](https://github.com/developmentseed/stac-semantic-search)

* Several of the AI chatbots have **Deep Research** capabilities that will spend several minutes crawling the web and researching any topic of your choice. 


<br/>
<br/>
<br/>
<br/>
<br/>

## AI Agents  
This is where LLMs start to feel more autonomous. We ask the AI to accomplish a specific goal and let it figure out how. This could include executing analysis on our local computer or in the cloud. 

<img width="150" alt="medium_autonomy" src="https://github.com/user-attachments/assets/f3eaaaad-f819-4286-a6e8-49bb36dc37fb" />

<br/>

<img width="458" alt="west_world" src="https://github.com/user-attachments/assets/bc99a647-aefa-47b9-826e-244d75b41209" />


<br/>
<br/>
<br/>
<br/>

### Model Context Protocol 

[Model Context Protocol](https://github.com/modelcontextprotocol) (MCP) is an open protocol that enables integration between LLMs and external software tool. 

<br/>

<img width="400" alt="Screenshot 2025-06-29 at 12 41 29 PM" src="https://github.com/user-attachments/assets/64bb3eec-939c-43f3-9c09-432c92ed1114" />

<br/>
<br/>
<br/>
<br/>

### QGIS with Claude
A great example of a geospatial MCP is connecting QGIS with Anthropic's Claude LLM. Once the [MCP is set up](https://github.com/jjsantos01/qgis_mcp) on your local computer, you can simply chat with Claude to accomplish all kinds of tasks within QGIS. 

<img width="1009" alt="Screenshot 2025-06-29 at 1 09 30 PM" src="https://github.com/user-attachments/assets/cb30b0a4-c862-4128-9d98-10cfb6d44df5" />

<br/>
<br/>

### Additional MPCs of Interest
* [MCP for Postgresql & PostGIS](https://github.com/crystaldba/postgres-mcp)
* [MCP for Geoserver](https://github.com/mahdin75/geoserver-mcp)
* [MCP for Label Studio](https://github.com/HumanSignal/label-studio-mcp-server)
* [MCP for Jupyter Notebook](https://github.com/jjsantos01/jupyter-notebook-mcp)

<br/>
<br/>
<br/>
<br/>

### Agentic Google Earth & Earth Engine
<img width="600" alt="Screenshot 2025-06-29 at 1 20 38 PM" src="https://github.com/user-attachments/assets/f8be8484-1f1c-4096-8d90-e4791584195b" />

https://www.google.com/earth/about/gemini/?utm_source=blog&utm_medium=research&utm_campaign=ewg-exp-25#signup

<br/>
<br/>

![earth_engine_logo](https://github.com/user-attachments/assets/6b1ee172-09b3-464f-b166-e89e4f428af3)

Google Earth Engine is a cloud-based platform that enables users to process and analyze geospatial data. It provides access to a massive collection of satellite imagery, weather data, and other geospatial datasets. Users can use Earth Engine to visualize data, create maps, and run geospatial analysis. Google handles all of the cyberinfrastructure allowing researchers to focus on their geospatial projects. It is a truly ground-breaking platform that allows planetary scale data analysis and facilitates collaboration.

Earth Engine is experimenting with Coding Agents that empower you to perform all kinds of spatial analysis with English-based prompts. Go [here](https://github.com/jeffgillan/earthengine-community?tab=readme-ov-file#agentic-analysis-in-google-earth-engine) to try it for yourself. 


<br/>
<br/>

### AI Native GIS

#### Mundi

<img width="700" alt="mundi" src="https://github.com/user-attachments/assets/a690f70b-a62c-417d-9085-f6bb117db9d0" />

https://app.mundi.ai/

<br/>

#### Klarety AI
https://klarety.ai/

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

# Topic 2. Geospatial Image Analysis

<img width="1006" alt="Screenshot 2025-06-29 at 1 40 35 PM" src="https://github.com/user-attachments/assets/637fc630-23bf-4004-b3a7-aec10cc6a60b" />

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

<a href="https://www.youtube.com/watch?v=1y5y9yklj2U">
  <img width="700" alt="waldo_drone" src="https://github.com/user-attachments/assets/5b30aeab-19ad-426d-afd5-cbd76a075a34" />
</a>

<br/>
<br/>
<br/>
<br/>

<a href="https://www.youtube.com/watch?v=n8oDldsIjlM">
  <img width="700" alt="waldo_drone" src="https://github.com/user-attachments/assets/d6486c03-d299-4c42-8cbf-42fc109f63a9" />
</a>

<br/>
<br/>
<br/>
<br/>

## Image Analysis Tasks
<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/class_approaches.png" width=600>

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

## Convolutional Neural Networks (CNNs)


A convolutional neural network (CNN) is a type of machine learning model that can be trained to recognize patterns in imagery that is somewhat analogous to how humans understand images. They work by scanning an image in small sections and looking for simple visual features like edges, corners, or colors. As the model processes more layers, it combines these simple features to detect more complex shapes, like eyes, wheels, or entire objects. This layered approach helps the network understand what is in the image without being told exactly what to look for. Over time, the CNN learns which features are most useful for identifying different objects, allowing it to make accurate predictions from raw image data.

<br/>
<br/>
<br/>

<img width="500" alt="cnn_features1" src="https://github.com/user-attachments/assets/c6a86ecf-f290-4c37-a8e5-83dcd851bfce" />

<img width="600" alt="cnn_features2" src="https://github.com/user-attachments/assets/05465649-3d5c-4bc0-b02d-a29d250c8275" />

<br/>
<br/>
<br/>
<br/>
<br/>


<img width="500" alt="conv_filter" src="https://github.com/user-attachments/assets/a3fef057-ca97-46b5-845e-b7376e431f19" />

<br/>
<br/>
<br/>
<br/>

![convolving](https://github.com/user-attachments/assets/b2686a81-32b6-449c-af95-936458f9e6a6)

<br/>
<br/>
<br/>
<br/>


![cnn_net](https://github.com/user-attachments/assets/ea84033d-4c3f-4b00-b257-6426b03542ec)

<br/>
<br/>
<br/>

Great Videos for Learning CNNs:

* [What are Convolutional Neural Networks (CNNs)?](https://www.youtube.com/watch?v=QzY57FaENXg) from IBM Technology

* [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) from 3Blue1Brown

* [How Convolutional Neural Networks Work](https://www.youtube.com/watch?v=FmpDIaiMIeA) from Brandon Rohrer

* [Convolutional Neural Networks Explained (CNN Visualized)](https://www.youtube.com/watch?v=pj9-rr1wDhM) from Futurology

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>



## Vision Transformer (ViT)

Vision Transformers (ViTs) are another type of machine learning model used to understand images, but they work differently than CNNs. Instead of scanning the image in small patches like CNNs, ViTs divide the image into larger blocks or "patches" and look at all of them at once. They use a method called attention to figure out which parts of the image are most important for the task—whether it's identifying a face or spotting a stop sign. This means ViTs are especially good at understanding relationships between distant parts of an image, something CNNs can struggle with. While CNNs build up an understanding layer by layer from local patterns, ViTs take a more global view from the start.

<br/>

[Vision transformer short](https://www.youtube.com/shorts/qPUYBX0C6ic)

[Vision transformer explainer](https://www.youtube.com/watch?v=vJF3TBI8esQ)


<br/>
<br/>

Yes, CNNs and Vision transformers are quite complex to understand. But you don't need to understand how an engine works to effectively drive a car!

<br/>
<br/>
<br/>
<br/>

## The Open Machine Learning Ecosystem

Many of the tools for machine learning are open and free to use. 




<img width="600" alt="Screenshot 2025-06-29 at 1 41 42 PM" src="https://github.com/user-attachments/assets/9681bc34-23ec-460c-a8f3-4bb09da3a7e2" />

<br/>
<br/>
<br/>
<br/>

Machine learning models are often compared to LEGO because they are built from modular components that can be assembled and customized for different tasks. Just like LEGO bricks can be stacked in countless ways to build anything from a car to a castle, machine learning models are made up of interchangeable parts—such as layers, blocks, and modules—that can be combined to create architectures for classification, detection, segmentation, and more. The foundation or "base" model, like a LEGO platform, provides a solid starting point, and specialized parts like prediction heads can be attached to serve specific functions. This modularity makes it easy to reuse pre-trained models and adapt them to new problems by simply swapping or fine-tuning certain pieces, rather than building from scratch each time.

<br/>
<br/>

<img width="494" height="280" alt="lego_blocks_ml" src="https://github.com/user-attachments/assets/dfa5b65d-1d4c-40c0-86a8-cb695e5f8da3" />



<br/>
<br/>
<br/>
<br/>

## Foundational Datasets (non-Earth Observation)

Yes, ML models often require a lot of training data. But pretrained models trained on millions of images already exist. We can build on top of them! 

#### COCO Dataset 
* 330k images (majority are labeled)
* 1.5 million object instances
80 object categores

#### ImageNet
14 million images
21,841 classes

#### Segment Anything SA-1B
11 million images
1.1 billion segmentation masks


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels.png" width=500>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels2.png" width=500>

<br/>
<br/>
<br/>


### Earth Observation Foundation Models

Huge datasets and pretrained models that are meant to make it easier/faster to do specific downstream tasks with few labels. 


[SatlasPretrain Models](https://github.com/allenai/satlaspretrain_models) 
* Individual Foundation models from Sentinel2, Landsat 8/9, and NAIP imagery
* Transformer and CNN backbones
* 307M labels
* You can add a variety of different prediction heads for several tasks

<br/>


[Clay](https://clay-foundation.github.io/model/index.html#)
* All-in-one foundation model trained on Landsat 8 & 9, Sentinel 1 & 2, NAIP, LINZ, and MODIS
* Self-supervise (no labels needed)

<br/>

[MMEarth](https://vishalned.github.io/mmearth/)
* Combines many views of Earth into one model – MMEarth learns from a mix of satellite images, radar scans, elevation maps, climate data, and more, giving it a richer understanding of our planet.

* Learns patterns without needing labels – Instead of relying on costly human-made maps, it teaches itself from massive amounts of raw data, making it useful anywhere on Earth.

* Boosts accuracy for many Earth-monitoring tasks – The model can be adapted to track changes in land, map vegetation, or detect flooding with less training data than traditional methods.



<br/>
<br/>
<br/>
<br/>
<br/>
<br/>


## General Machine Learning Workflow

<br/>
<br/>

<img width="800" alt="ml_workflow" src="https://github.com/user-attachments/assets/aadf509d-5a55-4f6b-b17e-90c874af3f0d" />

<br/>
<br/>

### Pretrained Models
A pretrained vision model is a neural network that has already been trained on a large image dataset and can be reused or fine-tuned for new computer vision tasks.

<br/>
<br/>

### Zero-Shot Prediction
Zero-shot prediction is the ability of a model to make accurate predictions on tasks or data it has never seen during training, using knowledge learned from other tasks.

<br/>
<br/>

### Fine-tuning
Fine-tuning is the process of taking a pretrained model and continuing its training on a new, typically smaller dataset to adapt it to a specific task.



<br/>
<br/>
<br/>
<br/

<br/>
<br/>
<br/>
<br/>

<br/>
<br/>


# Topic 3. Vision Language Models

## OpenAIs o3

## TerraMind 1.0
IBMs [TerraMind](https://github.com/IBM/terramind)

## AlphaEarth

## Geonadir

[Geonadir](https://geonadir.com) has an implementation of Segment Anything + [Ground Dino](https://huggingface.co/docs/transformers/en/model_doc/grounding-dino)

<img width="750" alt="geonadir_dino" src="https://github.com/user-attachments/assets/20853484-ea93-485a-87cd-d3c27548bc20" />

<br/>
<br/>

## SamGeo
The python library [SamGeo](https://samgeo.gishub.org/examples/swimming_pools/) has an implementation of segment anything + Grounding Dino 

<img src="https://i.imgur.com/4Q2qpMA.gif" width=600>

<br/>
<br/>

[RemoteCLIP](https://github.com/ChenDelong1999/RemoteCLIP) - A vision language foundation model for remote sensing

<br/>
<br/>

<img width="150" alt="high_autonomy" src="https://github.com/user-attachments/assets/b76ff8ba-7a70-4289-b7e3-9cd717489413" />