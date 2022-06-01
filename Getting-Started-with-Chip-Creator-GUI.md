# Getting Started with Chip Creator GUI

Chip Creator GUI is a batch tool developed for Integrated Circuit designers.  Chip Creator GUI reads design components and library information to create a Chip image with multiple layers of wire connection. You can create large chips with simultaneous preview of the design using Chip Creator GUI. 

## Prerequisites

* A valid Chip Creator GUI license and software

## Procedure


### 1. Starting the Tool
  Start the Chip Creator GUI Tool by entering the following command in Command prompt:  
  
`% setenv TOOL_HOME <path_to_Chip_Creator>`
  
`% $TOOL_HOME/bin/chip_creator_app`
  
`start_gui`

### 2. Importing the Design files
 To create design, import library info and design components using:
 *  In the GUI menu, select **File -> Open Design**  or 
 * Enter `read_file` command in CC_PROMPT (CC prompt)
   <p align="center" ><b>Figure 1. Open design from menu</b></p> 
 <p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Open%20Design.JPG">
</p>
    
 **Note:** *tech.lef* file must be imported first in the GUI. 
 
### 3. Verification of Inputs
Verify your inputs before moving to the next step by going to **Verify -> Inputs** in the GUI menu.   
  <p align="center" ><b>Figure 2. Verify input from menu</b></p>
<p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Verify_inputs.JPG">
</p>  
 
Once verification is completed, A text report (*Verify.txt*) is generated to indicate the number of inputs verified and issues if any. 

### 4. Creating Chip Outline
Creating chip outline can be done by both manual and automatic methods. 
* You can create automatic chip outline by selecting **Run -> Create auto outline**
* In the GUI menu, select **Edit  -> Draw Outline** to create manual outline or 
* Enter `create_outline`command in CC prompt with the corresponding value
  <p align="center" ><b>Figure 3. Create Auto Outline from menu</b></p>
<p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Create%20auto%20outlines.JPG"></p> 
  
**Note:** Distance is measured in Microns. 
 
 ### 5. Placing the Cells
 Place your cells within the chip border using: 
 * In the GUI menu, select **Run -> place all cells** or
 * Enter `place_cells -all` command  in CC prompt 
  <p align="center" ><b>Figure 4. Placing cells from menu</b></p>
<p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Place%20all%20cells.JPG">
</p>   
Cells once placed can be manually adjusted using the arrow keys. 
 
 ### 6. Connecting wires
Connect all the wires with the cells using:
 * In the GUI menu, select **Run -> connect wires** or
 * Enter `connect` command in CC prompt 

  <p align="center" ><b>Figure 5. Connecting wires from menu</b></p>
<p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/6141e28edd6794ef36950d7dc1fabae14f80f0d9/connect%20wire.JPG">
</p>

In the above method, wires are connected with different layers based on the *tech.lef* file. 
 You can also add custom layers if desired, by entering `set_layers` command in CC prompt. 

### 7. Verification of the Design
Once the design is completed, verify the design is free of errors through:
* `Verify` command in CC prompt or
* In the GUI menu, select **Verify -> All** 
  <p align="center" ><b>Figure 6. Verify all design from menu</b></p>
<p align="center">
  <img src="https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Verify%20all.JPG">
</p>  
Once verification is complete, a text report (*Verify.txt*) and a log file is generated to indicate the issues in design if any. 

It is recommended that you use a third-party tool to verify the design created using Chip Creator GUI. Incase of an issue, you can fix the issue and rerun the Chip Creator GUI until the design is accurate.


## Result
Once your design is complete, you can download a chip image. The chip image can be sent for manufacturing as an integrated circuit package that can be manufactured and used in various industries.

