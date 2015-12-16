**Q1: What is the benefit of using YAML format?**

**A1:** _If you format your "metainfo.txt" according to the YAML Styleguide it allows us to automatically create a Readme.md automatically and add it to your repository. This saves you the time to do it by yourself._

**Q2: Some of my datafields include lists of variables with an extra description. Is there a way to properly include them with YAML, which is also ok with your styleguide?**

**A2:** _If you want to include descriptions for your variables, you can do this as followed:_

_Input:_
 
_\- t : time points_

_Output:_

_\- k : kernel function_

_As you can see, an additional description for variable t and k has been added. Please make sure to use the correct syntax as shown in this short example. This allows us to automatically create the readme.md._