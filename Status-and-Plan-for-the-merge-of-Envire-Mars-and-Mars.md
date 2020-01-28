### Status

#### Buildconf for Development

This buildconf has been tested with Autoproj. It should contain all needed software to continue the development of the merge.

#### Robot Models

Works fine for Asguard and Crex. Motors were tested. Sensors not.

#### Loading Environments:

It couldn't load the Spacebot_cup environment surface

```

EnvireGraphViz::itemAdded] Name: terrain 0 0 -0.09
Failed to load object '
                PRIMITIVE
            ' from file '/tmp/mars/2380//dlr.tif'
load texture: diffuseMap
     texture file: /tmp/mars/2380/mm5.jpg
setGraphicsID 1 

```

#### Loading MLS Maps as environments:

I think that it has not included any of the code related to the simulations based on MLS Maps.

#### Rock integration

The master rock component does not compile with it. 

```

    /home/appuser/envireMars/simulation/orogen/mars/tasks/EntityFakeDetection.cpp:91:17: error: 'class mars::sim::CameraSensor' has no member named 'getEntitiesInView'
             camera->getEntitiesInView(visible_entities, minVisibleVertices);
                     ^
    /home/appuser/envireMars/simulation/orogen/mars/tasks/EntityFakeDetection.cpp:122:23: error: 'class mars::sim::SimEntity' has no member named 'getBoundingBox'
             iter->second->getBoundingBox(center,
                           ^
    tasks/CMakeFiles/mars-tasks-gnulinux.dir/build.make:710: recipe for target 'tasks/CMakeFiles/mars-tasks-gnulinux.dir/EntityFakeDetection.cpp.o' failed
    make[2]: *** [tasks/CMakeFiles/mars-tasks-gnulinux.dir/EntityFakeDetection.cpp.o] Error 1

```


The envire-mars rock orogen component does not compile with it either:

```

    /home/appuser/envireMars/simulation/orogen/mars/tasks/IMU.cpp: In member function 'virtual bool mars::IMU::startHook()':
    /home/appuser/envireMars/simulation/orogen/mars/tasks/IMU.cpp:48:50: error: 'class mars::interfaces::ControlCenter' has no member named 'graph'
         SimNodePtrItemIter imuNodePtrIter = control->graph->getItem<SimNodePtrItem>(_name.value(),0);
                                                      ^
```

### Plan

1st Phase:
- [ ] Adapt the loading of classical Mars environments in [Anna's fork of Mars](https://github.com/annaborn/mars)
- [ ] Adapt the mars orogen component in a branch `merge_phase_1` of the [envire/simulation-orogen repo](https://github.com/envire/simulation-orogen-envire_mars)
- [ ] Test
- [ ] MR to mars and orogen mars

2nd Phase:
- [ ] Add the loading of MLS environments. There is a [version of Mars developed in Entern](https://github.com/envire/simulation-envire_mars/tree/envire_managers) which handles this. 
- [ ] Adapt the mars orogen component
- [ ] MR to mars and orogen mars 
