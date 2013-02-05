Projects are modules for managing test vectors, their generation, saving and loading.

Projects are identified by their "project constant" (to be found in _EACconstants_) which is used in EACirc configuration file. Every project has to be inheritted from abstract _IProject_ interface and provide implementation at least to methods _generateTestVectors()_ and _shortDescription()_. Projects may access and use all global resources, such as global settings and various random generators (full account of globally accessible resources and their limitations can be found in [framework components description](Framework-components)).

### Description of virtual IProject methods
* **generateTestVectors()**  
  The most important method for project. When called, new set of test vectors according the configuration in [global settings](Configuration-file) shall be generated and saved in globally accessible resources (see [framwork components](Framework-components)). This method must be implemented in project.
* **shortDescription()**  
  Short human-readable description of project purpose. This method must be implemented in project.
* **loadProjectConfiguration()**  
  Load project-specific settings from main configuration file. Root of the configuration file is handed in argument (it should neither be modified not deallocated). Project configuration should be kept in single structure and its address shall be provided in globally accessible resources as _(void*)_ type. You should **not** use any random or other global resources changing the state in this method.
* **initializeProject()**  
  Initialize project structures (allocate memory, etc.). Headers for human-readable test vector file shall be created here. You should **not** use any random or other global resources changing the state in this method.
* **initializeProjectState()**  
  This initialization is run just once, after loading project configuration and before generating the first set of test vectors. The state created in this method should be able to be saved/load via saveProjectState()/loadProjectState().  
    _note: When recommencing computation and loading project state, this method is not called at all!_
* **saveProjectState()**  
  If project maintains internal state, it shall be completely savable and recoverable (to enable computation recommencing). Saved state is a dynamically allocated XML structure with root node _project_ and attributes _type_ (containing project constant) and _description_ (containing short human-readable description).  
  _note: Do not save or load state of globally accessible resources, as state of these is managed by the framework._  
  TBD: generation of root project element should be in IProject layer, not in projects themselves.
* **loadProjectState()**  
  Load complete project state (check project type).  
  TBD: check project constant at IProject layer.