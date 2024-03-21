# Welcome to the dftex wiki! 🧱 🔨 In construction....


## Fast start & TL:DR : Creating a simple plot
- dftex plots takes ```std::vector<double>``` as input points for both X and Y data series.
- Each plot viewbox sizes according to a reference trace. This means that if multiple traces are to be plotted on the same pane, only the reference series will fit & others can be cut by the view.

Below is the process of creating a new plot considering two equally-sized vectors of double precision digits ```time``` and ```wave```.


```cpp
//First, create a window using the WaveViewerConfig structure
WaveViewerConfig wcfg;
wcfg.winTitle = "Dftex WaveView";
wcfg.xsize = 1100;
wcfg.ysize = 600;


//Initialize a PlotPaneTitle structure {string title, int offset_x, int offset_y, int fontSize}
PlotPaneTitle title{"New plot o_O", 0, 0, 18};

/*Create a PlotPane
PlotPane(int xpos,                  X Offset Position on the main window
         int ypos,                  Y Offset Position on the main window
         int width,                 Plot pane width
         int height,                Plot pane height
         int xticks,                Plot pane # of tick bars in X direction
         int yticks,                Plot pane # of tick bars in Y direction
         int xlabels,               Plot pane # of labels X direction
         int tickLabelPrecision,    # of decimal places displayed on tickmarks
         PlotPaneTitle title);      Pane title, initialized PlotPaneTitle structure*/ 

PlotPane wave1(50, 300, 1000, 200, 25, 2, 3, 2, title1);

//Set the viewBox to get full fitting of the reference curve
wave1.SetXYReferenceSerie(&time, &sinewave, time.size());
```
