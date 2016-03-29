Note: If you have any questions, just double click and add them.

General Topics
==========

Why Windows?
------------
Excellent question! The previous version of Tooll was OpenGL, 3d-framework with which we had a lot of problems. So this time, we decided to try something new and go for Direct-X 11. Additionally C# and .NET is very nice for development. Eventually, we might port T2 to Mac and or even HTML5/JS but for the time being, it's limited to Windows.

Oh nooo, Tooll crashes!
--------------------
Whenever tooll crashes, we wanna know. Please  [[report a new issue|how to submit bugs|]] and attach the crash-report.txt. If you can remember what you did before the crash, perfect, But if you can even reproduce the crash, it's quite likely that we fix it right away!

Why 2 L?
--------
It's an mislead attempt to be funny. It's a reference to Wer*kk*zeug combined with a hint of the German word [toll](http://www.dict.cc/german-english/toll.html). 


Using tooll.io
==========
Is there no "project" file? Everything has to be a combination of operators?
-------
Yes indeed. The central entry point is the "Default"-operator. It's a local(!) user-specific playground. Bigger projects are structured within their own Operators (e.g. "Square"). These project-Operators have their own namespace (e.g. "projects.square"). Any Operator-Type created inside an project name-space derives that namespace. By this, things stay halfway organized.

How does lighting and shading work
---------------------
Read about this topic more under [[Materials, Lighting and Shading]]

Pitfalls
========

Tooll doesn't start (at all)
------------------
Sadly, there are many potential reasons for this behavior. Make sure that:
- You installed the latest version of [[http://www.microsoft.com/en-us/download/details.aspx?id=30653|.net 4.5]]
- You have a recent graphics card with latest drivers (we require a DirectX11 compatible graphics card)
- Your Windows is at least Win7
- Your Windows is 64bit
- You start tooll with admin rights.


Tooll suddenly doesn't start anymore
---------------------------------
- Try to remove the `./Temp/Cache/` directory

Tooll exits with its crash-report window
------------
- Sadly, there're a couple of known ways to crash Tooll. Please check this list first.
- Can you reproduce the problem? Great! Please [[report a bug|how to submit bugs]].

Tooll crashes with "The Application stopped working"
-------------------
Sadly, it's really hard to determine what went wrong. Often this happens through extreme memory consumption. You can send us the latest Log-File from the `Logs/` folder so we might be able to identify the cause of that.