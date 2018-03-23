Follow the instructions in the README files in the root directory of the Textpresso projects to compile Textpressocentral library, web application, and tools.

### Link external literature files
This function links external Lucene indices and tpcas files to the Textpressocentral instance.
Firstly, the location containing the literature files must be specified by running the following command:
```{r, engine='bash'}
./tpctl.sh set_literature_dir <literature_location>
```
from the root of Textpressocentral project.

Note that <literature_location> must be a directory that contains two subdirectories, namely **tpcas** and **luceneindex** containing respectively the cas files and the Lucene indices files. The luceneindex directory must contain also a filed named **subindex.config** which specifies the names of the indices to be read by *tpc* application.

To link the literature files, run the following command:
```{r, engine='bash'}
./tpctl.sh link_literature
```

### Activate Textpressocentral
This function links cgi-bin resources and activates apache2 fastcgi module. In addition, it calls the link_literature function if the literature location has been set (see above).
To activate Textpressocentral, run the following command:
```{r, engine='bash'}
./tpctl.sh activate
```

### Uninstall Textpressocentral
To remove all the installed files, run:
```{r, engine='bash'}
./tpctl.sh uninstall
```
This will delete all files in /usr/local/textpresso and the Textpressocentral files in the cgi-bin directory.