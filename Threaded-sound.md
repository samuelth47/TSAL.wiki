In the previous tutorial have seen how to play a note. In this tutorial, we will see a more complex "Hello world!" example utilizing the multithreading capability of TSAL.

***Linux/Mac/Cygwin users***: Start off by creating a folder and name it "Tutorial2". Create a file inside of Tutorial2 and name it "threadedHello.cpp". Then, navigate to the cloned TSAL folder and into the genericMakefile folder. Copy the Makefile into Tutorial2 and change the "TARGET" line so that "program" is now "threadedHello". Follow the steps in the [[Building Programs]] page on how to compile and run the program (this is a single-file program).

Since we are going to use multiple threads, we need to include the OpenMP:

~~~{.cpp}
#include "tsal.hpp"
#include <omp.h>

using namespace tsal;
}
~~~

Now we will use the threading nature of TSAL to multithreaded sound. Each synth will get its own thread and play a pitch based on that thread id.

~~~{.cpp}
#include "tsal.hpp"
#include <omp.h>

using namespace tsal;

int main() {
  int numThreads = 2;
      
  // Create the mixer and array of synths
  Mixer mixer;
  std::vector<Synth> synths(numThreads, Synth(&mixer));

  // Setup omp with a number of threads
  omp_set_num_threads(numThreads);
}
~~~

Let us add the omp parallel block and use the number of threads provided

~~~{.cpp}
#include "tsal.hpp"
#include <omp.h>

using namespace tsal;

int main() {
  int numThreads = 2;
      
  // Create the mixer and array of synths
  Mixer mixer;
  std::vector<Synth> synths(numThreads, Synth(&mixer));

  // Setup omp with a number of threads
  omp_set_num_threads(numThreads);

  // Run the parallel block
  #pragma omp parallel
  {
    int id = omp_get_thread_num();

    // Add the synth to the mixer
    mixer.add(synths[id]);
    synths[id].setVolume(.5);
    
    // Start playing a pitch based on thread number
    synths[id].play(C4 + 5 * id);

    // Wait for a second
    Util::thread_sleep(1000);

    // Stop playing 
    synths[id].stop();
  }

  return 0;
}
~~~