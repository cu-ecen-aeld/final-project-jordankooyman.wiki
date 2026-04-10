# Overview
This page provides an overview of Jordan's contribution to SPI Display Userspace Driver final project.

# Video Outline
[Video Link](https://youtu.be/s7fEDW3NSCU)

The video demonstrates:
- A Raspberry Pi 4B with an ILI9488-based 480x320 LCD Display connected via SPI
- The RPi4B boots and immediately starts running a demo, run from a Buildroot-generated Linux image
- Connected Serial terminal shows/verifies the image was generated using Buildroot
- The demo showcases drawing a series of squares across the display without clearing the prior graphics, showcasing smearing and partial display updates.
- The demo showcases single-pixel drawing across the display in a bouncing animation
- The demo showcases text drawing in the center of the display (redrawn every frame, so it is always on top)
- The demo showcases full display drawing of multiple colors
- The demo showcases line drawing and demonstrates the differences in speed of both computation and drawing small vs large regions

## Challenges
The challenges I faced in this project were:
- LD7138-based display bring-up
- ILI9488-based display bring-up
- Attempting to reference Buildroot projects from different versions and reconcile it against the newer Buildroot version I used, found AI explanations to be more useful and faster to understand. Afterwards could see what I learned reflected in the sources I referenced at least partially.
- Relying heavily on AI tools to increase development speed and familiarity with AI tools
- Recognizing when the AI is hallucinating and how to resolve it
- Understanding how to draw different graphics primitives and how to manage a framebuffer in memory

## Lessons Learned
The most important lessons I learned from this project were:
- Trying to bring up an unfamiliar display without a reference manual and only the driver IC's manual and a few screenshots of the datasheet found online is very difficult and requires much more hardware knowledge than I currently posses.
- AI tools can be incredibly useful to speed up development and to parse outputs, but they drift/hallucinate over time. This speed depends on the model used. I found Claude Sonnet 4.6 to last the longest before the drifting became a major hindrance. A general rule of thumb I found is to limit chat sessions to 2-3 prompts max, and making the last prompt (maybe prompt 4) a request to generate a markdown summary of the conversation with context to continue this in a new AI chat session, then using this summary file and any other relevant documents to start a new chat session.
- Some issues when using AI tools include poor code quality, completely wrong assumptions, changing requirements or assumptions on the fly, as well as not understanding the code written since it was not written by you and was done much faster, feels much more like using someone else's code but it should have the interface compatible with your situation.
- AI can write reasonably good code, but it takes multiple passes (different chat sessions, ideally different models as well) of writing and reviewing, with very well defined requirements up front. These requirements can also be AI generated, but have to be reviewed thoroughly with at least some human oversight. Documentation writing for written code is a strength of AI, but the work done still needs to be checked carefully. Another significant strength of AI is parsing error outputs and sometimes even detecting logical errors in code.
- It took me the same amount of time to AI generate and revise/test the entire HAL/SPI layers as it did to write the graphics functions more manually (I still used AI autocomplete suggestions but found these to be less accurate but still time saving, as well as AI-generated descriptions of how the functions should be implemented at a high level). The time savings is incredible, but it does come at the cost of code quality.
- The time saved during development of complicated parts of code or hardware is instead spent on debugging. This is only mitigated when the work being done is very well established already and just needs to be adapted to a specific situation where it can be rewritten from the ground up to match the situation as opposed to adapting something else to work.
- Claude Code seems to work rather well, but it includes so many hidden prompts that the AI token usage of the tool is extravagant and unsustainable without spending a lot of money on it. I found doing regular chat sessions and just including the files worked nearly as well and used far fewer tokens. Github Copilot in VSCode provides a reasonable middle ground that does not use too many tokens, offers a variety of models that it can automatically switch between, and has good integration with the development environment. Limiting the length of chat sessions is still advisable though.
- AI can help with hardware debugging fairly well, and to do so enforces good documentation practices of the debugging, but it is still flawed and does drift and seems to do so more significantly in this application.