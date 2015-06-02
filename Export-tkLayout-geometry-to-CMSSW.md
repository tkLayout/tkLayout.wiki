The workflow is as follows:  
1) generate XML files in tkLayout with an option "--xml".  
2) copy the files into the corresponding directories in CMSSW.  
---- If you are not sure where to put your XMLs, try the following script. Specify your configuration file at \<YOUR_CONF_WITHOUT_DOT_PY\>, e.g. step2_DIGI_L1_L1TrackTrigger_DIGI2RAW (Note that you don't need ".py"). Run it as a python script.  

    #! /usr/bin/env python
    # This script expands your configuration with dumpPython() and
    # search the directory where you have to copy your XMLs.
    import os,re
    # load configuration file
    import <YOUR_CONF_WITHOUT_DOT_PY> as myconf
    process = myconf.process

    # xml list to be replaced
    xmllist = [ "tracker.xml",
                "trackerStructureTopology.xml",
                "trackersens.xml",
                "trackerProdCuts.xml",
                "trackerRecoMaterial.xml" ]

    # temporary output
    tmpfilename = "out.tmp"
    tmpfile = open(tmpfilename,"w")
    tmpfile.write(process.dumpPython())
    tmpfile.close()

    tmpfile = open(tmpfilename,"r")
    counter = 0
    while tmpfile:
            confline = tmpfile.readline()
            for axml in xmllist:
                    if re.search(axml,confline):
                            counter += 1
                            todir     = re.sub(axml,"",confline).split("'")[1]
                            pkgdir    = todir.split("/")[0]
                            pkgsubdir = todir.split("/")[1]
                            print str(counter) +") Necessary package : " + pkgdir + "/" + pkgsubdir
                            print "Put your " + axml + " into " + todir
                            print ""
            if confline=="":
                    break

    # clean up
    os.remove(tmpfilename)

Output example:  

    1) Necessary package : Geometry/TrackerCommonData
    Put your tracker.xml into Geometry/TrackerCommonData/data/PhaseII/BarrelEndcap5D/

    2) Necessary package : Geometry/TrackerCommonData
    Put your trackerStructureTopology.xml into Geometry/TrackerCommonData/data/PhaseII/Pixel10D/

    3) Necessary package : Geometry/TrackerSimData
    Put your trackersens.xml into Geometry/TrackerSimData/data/PhaseII/Pixel10D/

    4) Necessary package : Geometry/TrackerRecoData
    Put your trackerRecoMaterial.xml into Geometry/TrackerRecoData/data/PhaseII/Pixel10D/

    5) Necessary package : Geometry/TrackerSimData
    Put your trackerProdCuts.xml into Geometry/TrackerSimData/data/PhaseII/Pixel10D/

Remark:  
Currently the pixel geometry is just copied from an old configuration (3 pixel discs). To add pixel discs e.g. Pixel10D configuration, you have to add them by hand.
This is necessary for the files that include pixel information (trackerStructureTopology.xml, trackersens.xml, trackerRecoMaterial.xml, trackerProdCuts.xml).
This will be unnecessary in near future.  

### If you change the modules
       ERROR: DDD sensitive detectors do not match Geant4 ones.
...
