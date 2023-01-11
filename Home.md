# HLS-Zybo wiki
This wiki is created and maintained by Deverne, reader will find 
- a general description of HLS technology, it's pros and cons from both technical and business point of vue
- a presentation of IP design flow using using Vitis HLS 2020.2 
- a best practice guide

To perform this lab you will need
- Vitis HLS 2020.2
- ImageJ
- ~30 minutes

## HLS technology presentation
HLS santds for "High Level Synthesis" and has been developped since 2001 in several silicon lead companies such as Xilinx. Its main goal, from a business point of vue, is to allows gateware design engineers to produce IPs much faster which brings project development cost down to 1/5 of the inital budget (from our experience sometimes to a 1/10 depending on the HLS tool or the considered design to produce).

HLS technologies allows this breakthrough by 
- letting designers to describe IPs using "dataflow paradigm" instead of "register level paradigm" in order reduce the time required to debug synthaxic errors
- automate, as much as possible, the description of standard interface
- automate validation procedure and add early bug detection features

There are some common thoughts on HLS tools such as "not ressource efficient", which was true in the past in the case of Vivado design suite, and it will be possible to acheive better ressource optimizations using classical methods (using HDL) however the cost for these optimization gets outragesly higher with HLS tools getting more efficient with continuous releases. 

## IP design flow

This section, presents a typical design process. The chosen example is a simple DMA reading an image from a shared memory and transmit signal with a stream fashion.

### Step 1 : System design
Like for any engineering subject we start of with a drawing of our IP; at this stage we do not have to consider which technology we might be using, we focus on the "what" not on the "how".

As presented in this introduction, what we want to create is a function that will read an input from a memory and output it on a stream standard. For the memory side we know we will have to instanciate a memory transfer protocol, there are a few of those in the industry such as Wishbone or Avalon, in the Xilinx environnement we will use a AXI4 standard. For the video stream interface a common choice is the AXI4-stream standard.

a description of these standard is given here :
- AXI4 			: https://circuitcellar.com/research-design-hub/design-solutions/understanding-the-amba-axi4-spec/
- AXI4-stream 	: https://docs.xilinx.com/r/en-US/ug1399-vitis-hls/How-AXI4-Stream-Works

At this point, we may be tempt to create an ultra-light design that connects our AXI4 interface to the AXI4-Stream bus. However, this will eventually result in a very poor exploitation of memory interface which then results in a poor real time processing performance. To be more specific, memory access start always with what's called a "handshake" during this process the IP sends to the memory controller informations about the transfer to be done (the adress, quantity of data to read/write)  and perform primary checks (Is the controller ready or not ?) handshake procedure itself does not take a lot amount of time however. Imagine performing this small task times the number of pixels in a image and this will increase by fair amount the time needed to accomplish the full transfer.

We will see during validation section the consequence of such design. 

To prevent this behavior we need to perform what's called a "bursting access" meaning performing the leaste possible amount of handshakes during the image transfer. Since we are working with images, let's pretend we want to transfer the image line after line, that way we use, ideally, one handshake to acquire a line.

In order to do so, we need a "local memory buffer" (also called line buffer in this case)

A synoptic diagram of the design is given below :

*comming soon*


### Step 2 : Dataflow development
Dataflow development consist of establishing the basic description of our main components for both the actual IP design and the testbench we are going to use later on.

In our case, we have to find a way to describe 
- external main memory
- AXI4 interface
- AXI4 stream interface
- line buffer
- Generic AXI4 stream consummer

As best practice, we tend to consider first interfaces and testbench componens before getting into the internal components. We offtently refer to this step as "establishing layout"


*comming soon*

### Step 3 : Dataflow validation
Once with described our first version of the dataflow we are able to validate the correct description of our function. We will not evaluate, at this stage, the real-time processing factor ; In other terms, we want to validate that the image is red from the external memory model, transfered to the line buffer and finally consumed by the processing IP model on the output.

This phase offently confuse most gateware designers because we are still far from FPGA implementation. Remember that most of embedded algorithms were firstly designed on a MBSE (Model Base System Engineering) using dedicated software like Simulink/Matlab. We're not applying much different method here.

In order to perform dataflow validation on Vitis HLS start "C simulation" using this icon

*comming soon*

You will see that C simulation is nothing more than compiling the C program and execute it.

Open ImageJ select import>text image navigate to ** and open Output.txt, this image should look exactly like your input image.

To perform a proper verification, use Process > Image calculator, select Input.txt and Output.txt and perform substraction. The output of this process should be a black image.


### Step 4 : Gateware development
At this step we've created our layout and validated it, now, it is time to add implementation context in our layout. To do so we will use directives
which are sorts of commands meant to explain to the tool what sort of architecture we want to generate. 

The tool will autonomously take decisions on implementation if the designer does not constraints it with directives. Remember that the primary order to the tool is "Generate an VHDL in order to move data from point A to point B" without the awarness of your project contraints in terms of real time processing or ressource utilization. Meaning as long as data is effectively moved from A to B it doesn't matter if 90% of FPGA is used or if the frame rate is 0.2Hz (this is the core of the bad reputation of HLS tool)

For the sake of pedagogy let's synthesize the design and test it out. Press this icon to start high level synthesis

let's take a look at reports see what happened

*comming soon*

Now to get an overview of real-time capabilities of this design let's start a co-simulation. This will generate HDL testbench and execute vivado simulator,we will then be able to check our chronogram.


let's take a look at waveform by calling vivado simulator GUI

*comming soon*



- input/ouput configuration

- internal ressource description

- sequencer description

### Step 5 : Gateware validation
As last step, we  are ready to evaluation our IP like we usually do using an HDL simulator, by default Vitis HLS will use vivado simulator. 

In order to perform dataflow validation on Vitis HLS start "C simulation" using this icon

### Final step, a comment on methodology  


## Best pratcice guide

