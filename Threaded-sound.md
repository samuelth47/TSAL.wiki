In the previous tutorial have seen how to play a note. Now we will see a more complex "Hello world!" example utilizing multithreading capability of TSAL.

***Linux/Mac/Cygwin users***: Start off by creating a folder and name it "Tutorial2". Create a file inside of Tutorial2 and name it "threadedHello.cpp". Then, navigate to the cloned TSAL folder and into the genericMakefile folder. Copy the Makefile into Tutorial2 and change the "TARGET" line so that "program" is now "threadedHello". Follow the steps in the [[Building Programs]] page on how to compile and run the program (this is a single-file program).

Now we will use the threading nature of TSAL to multithreaded sound. Each synth will get its own thread and play a pitch based on that thread id.

