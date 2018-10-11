### Status and Roadmap for the merge of Envire Mars and Mars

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

The envire-mars rock orogen component does not compile with it either:

```

    /home/appuser/envireMars/simulation/orogen/mars/tasks/IMU.cpp: In member function 'virtual bool mars::IMU::startHook()':
    /home/appuser/envireMars/simulation/orogen/mars/tasks/IMU.cpp:48:50: error: 'class mars::interfaces::ControlCenter' has no member named 'graph'
         SimNodePtrItemIter imuNodePtrIter = control->graph->getItem<SimNodePtrItem>(_name.value(),0);
                                                      ^
```

### Roadmap

1st Phase:
- [ ] Adapt the loading of environments
- [ ] Adapt the mars orogen component 
- [ ] Test
- [ ] MR to mars and orogen mars

2nd Phase:
- [ ] Add the loading of MLS environments
- [ ] Adapt the mars orogen component
- [ ] MR to mars and orogen mars 

### 1st Phase

Changes for loading the environment are done in [Anna's fork of Mars](https://github.com/annaborn/mars)
Changes for adapting the mars orogen component are done in a branch merge_phase_1 of the [envire/simulation-orogen repo](https://github.com/envire/simulation-orogen-envire_mars)