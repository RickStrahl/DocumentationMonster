# What's new in Documentation Monster

## 0.7
<small>not released yet</small>

* **Improve Template Error Page**  
The template error page now displays more detailed error information including separately handled compiler and runtime errors along with line of code reference plus source code to point at the code that's causing the problem.

* **Improved Error Handling and Faster Template Execution**  
Optimized template execution by removing generated code tracking and compiling to release mode rather than debug mode. When errors occur we re-run the template in debug mode to provide error information. This should improve render performance and reduce memory overhead during project compilation.

* **Add VsCode `.dmhtml` Extension for Templates**  
Add a VS Code addin that installs with installation and adds support for `.dmhtml` template syntax that adds handlebar like syntax into Html with formatting.

* **Fix SFTP Uploads**  
Fix connection issues with TLS 1.2 uploads. Only TLS 1.2 is support - there's no support for TLS 1.3 due to non-support for session resumption.

* **Fix Link Checker for Inline Links/Anchor**    
Fixed the link checker so that inline links are also checked properly based on Markdown expansion rules for headers. Previously anchor links all flagged as broken as they were not checked as anchors  and failed link validation.

* **Fix: `[[_TOC]]` and [TOC] handling**  
We now support either `[[_TOC_]]` or `[TOC]` as embeddable Table of contents place holders. These tags need to be at the beginning of the line by themselves in order to render an auto-Toc in their place.



