# HLS-Zybo wiki
This wiki is created and maintained by Deverne, reader will find 
- a general description of HLS technology, it's pros and cons from both technical and business point of vue
- a presentation of IP design flow using using Vitis HLS 2020.2 
- a best practice guide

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





## Best pratcice guide

