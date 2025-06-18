On this page, I am sharing the setup I use to work on the BokehJS source code. Before getting started, you will need to [set up a development environment](https://docs.bokeh.org/en/latest/docs/dev_guide/setup.html#setting-up-a-development-environment).

## Command line

When I am working on BokehJS, I open two different terminals and run the following two sets of commands.  

You will need to modify the first line in each of the following blocks to match the path to Bokeh on your machine.

### Terminal 1 - TypeScript watch

This shell runs a process that re-compiles BokehJS whenever I save my changes to the TypeScript source files.

```
conda activate bkdev
cd ~/dev/bokeh/bokehjs
export BOKEH_DEV=true 
node make watch
```

### Terminal 2 - Devtools server

This shell runs a web server with examples that I can connect to with my web browser. 

```
conda activate bkdev
cd ~/dev/bokeh/bokehjs
export BOKEH_DEV=true
node test/devtools server
```

## Browser

I then go to http://127.0.0.1:5777/bokeh/examples/ in my browser and I find an example that utilizes the part of BokehJS that I am working on. 

For example, if I am working on box annotations at `bokeh/bokehjs/src/lib/models/annotations/box_annotation.ts`, then I would go to http://127.0.0.1:5777/bokeh/examples/basic/annotations/box_annotation. I make changes to the TypeScript and wait for the `node make watch` process to finish re-compiling BokehJS with my latest changes. Then I refresh the browser window and look for my changes reflected in the example page.

