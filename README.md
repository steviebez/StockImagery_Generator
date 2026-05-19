#WIP PROJECT
##Automatically generate artwork from analyzing trends either from webscraping but more specfically from trend documentation supplied by stock imagery websites.

Agentic workflow where the agentic does the following:
- Parse a PDF created from datasets or more common supplied by distributors 
- Generate prompts/system prompts/ webscraping metadata commands/task specfic that help an SDXL or FLUX model generate imagery
- Review assets and either discard/regenrate or amend the artwork dependant on agentic scoring system
- Tag relevant artwork towards relevant trends using tagging and metadata
- Upload scheduler - designed to optimize uploading to multiple platforms dependant on their policies or trend document
- Create a review gradio UI for final approval of artwork before they go for tagging and then uploading. 

Tech stack:
###Core LLM / LangChain                                                                                                      
langchain langchain-openai langchain-community langchain-core
                                                                                                                              
###PDF parsing                                                                                                               
pymupdf pdfplumber                                                                                           
                                                                                                                              
###Pydantic                                                                                
pydantic                                                                                                     
                                                                                                                              
###Local embeddings + CLIP                                                                     
sentence-transformers transformers                                                                           
                                                                                                                              
###Image generation                                                                           
torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121                              
diffusers accelerate safetensors                                                                             
                                                                                                                              
###Image processing                                                                                                          
Pillow opencv-python                                                                                         
                                                                                                                              
###Gradio UI                                                                                  
gradio                                                                                                       
                                                                                                                              
###Utilities                                                                                                                 
tiktoken numpy pandas                                                                                        
                                                                                                     
