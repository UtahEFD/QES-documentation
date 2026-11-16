QES-Winds
=========

Introduction
------------

Quick Environmental Simulation (QES) is a microclimate modeling platform
for computing three-dimensional environmental scalars in urban areas and
over complex terrain. It builds on the FORTRAN-based QUIC (Quick Urban
and Industrial Complex) dispersion modeling system originally developed
by the University of Utah and Los Alamos National Laboratory
:cite:`brown2013quic`, and is under active development as a
collaboration between the University of Utah and the University of
Minnesota Duluth.

QES-Winds is the fast-response three-dimensional diagnostic wind model
within QES. Written in C++ and accelerated with CUDA dynamic
parallelism, it computes rapid mass-conserving wind fields. The figure
below summarizes the high-level workflow of the solver.

.. figure:: images/QES_flowchart.png
   :name: fig:QES_flowchart
   :width: 17cm

   **Flowchart of the QES-Winds wind solver.**

Mass Consistent Solver
~~~~~~~~~~~~~~~~~~~~~~

Staggered Grid
^^^^^^^^^^^^^^

QES-Winds discretizes the computational domain on a staggered grid, as
shown below.

.. figure:: images/staggered_grid_full.png
   :name: fig:staggered_grid
   :width: 11cm

   **Staggered grid representation of the domain.** Velocity components
   are stored at cell faces; Lagrange multipliers and related solver
   fields are stored at cell centers.

The velocity components (:math:`u`, :math:`v`, and :math:`w`) are
face-centered, while the Lagrange multipliers (:math:`\lambda`), the
divergence of the initial wind field (:math:`R`), and the solver
coefficients (:math:`e`, :math:`f`, :math:`g`, :math:`h`, :math:`m`, and
:math:`n`) are cell-centered. Because the finite-difference scheme
depends on neighboring cell values, the first and last cells in the
:math:`x` and :math:`y` directions, and the last cell in the :math:`z`
direction, are not updated during the solve; their velocities remain
equal to the initial field. A layer of ghost cells is placed beneath the
bottom surface so that velocities in the first fluid layer can be
computed. Lagrange multipliers in the ghost layer are set equal to those
in the first fluid layer, imposing a zero-gradient boundary condition
and supplying the required neighbor values for the finite-difference
stencil.

Poisson Equation
^^^^^^^^^^^^^^^^

QES-Winds computes mass-conserving wind fields with a variational method
rather than with slower, momentum-conserving solvers
:cite:`kim2014effects`. Although the formulation uses reduced-order
physics, the resulting fields compare well with higher-order models in
both idealized :cite:`hayati2017comprehensive` and realistic urban
settings :cite:`neophytou2011inter`. The method minimizes the difference
between an empirically parameterized initial wind field
:cite:`singh2008evaluation` and the final mass-consistent field. Those
empirical parameterizations represent building-induced features such as
downstream wake cavities. The variational analysis leads to a Poisson
equation for the Lagrange multipliers :math:`\lambda`:

.. math::

   \label{poisson}
   \frac{\partial^2\lambda}{\partial x^2} + \frac{\partial^2\lambda}{\partial y^2} + (\frac{\alpha_1}{\alpha_2})^2\:  \frac{\partial^2\lambda}{\partial z^2} = R

where :math:`R` is the divergence of the initial wind field:

.. math::

   \label{divergence}
    R = -2\,\alpha_1^2\,\Bigg[\frac{u_{i+1/2}^0-u_{i-1/2}^0}{\Delta x} + \frac{v_{j+1/2}^0-v_{j-1/2}^0}{\Delta y} + \frac{w_{k+1/2}^0-w_{k-1/2}^0}{\Delta z}\Bigg]

The final velocity field is updated using Euler-Lagrange equations:

.. math::

   \label{eu-lag1}
    u = u^0 + \frac{1}{2\,\alpha_1^2\,\Delta x}\,[\lambda_{i+1\,,j,\,k}-\lambda_{i,\,j,\,k}]

.. math::

   \label{eu-lag2}
    v = v^0 + \frac{1}{2\,\alpha_1^2\,\Delta y}\,[\lambda_{i,\,j+1,\,k}-\lambda_{i,\,j,\,k}]

.. math::

   \label{eu-lag3}
    w = w^0 + \frac{1}{2\,\alpha_2^2\,\Delta z}\,[\lambda_{i,\,j,\,k+1}-\lambda_{i,\,j,\,k}]

The Poisson equation is solved with Successive Over-Relaxation (SOR), a
faster-converging variant of the Gauss–Seidel method. Applying SOR to
the equation for :math:`\lambda` gives:

.. math::

   \label{SOR}
   \begin{split}
    \lambda_{i,\,j,\,k} & = \frac{\omega\Bigg[(\Delta x)^2 R_{i,\,j,\,k}+e\,\lambda_{i+1}+f\, \lambda_{i-1}+A(g\,\lambda_{j+1}+h\, \lambda_{j-1}) + B(m\,\lambda_{k+1}+n\, \lambda_{k-1})\Bigg]}{e+f+g+h+m+n}\\
    & +(1-\omega)\lambda_{i,\,j,\,k}
    \end{split}

Here :math:`e`, :math:`f`, :math:`g`, :math:`h`, :math:`m`, and
:math:`n` are boundary-condition coefficients, and :math:`A` and
:math:`B` are domain constants. The SOR relaxation factor is
:math:`\omega = 1.78`. Solid surfaces use a Neumann condition
(:math:`\partial\lambda/\partial n = 0`); inlet and outlet surfaces use
:math:`\lambda = 0`.

Solver Types
^^^^^^^^^^^^

QES-Winds provides four SOR solvers: one CPU implementation and three
GPU implementations (dynamic parallelism, global memory, and shared
memory). The CPU solver is useful for smaller cases, but it is serial
and becomes slow on large domains relative to the GPU options. Details
of the solver implementations are given in :cite:`Bozorgmehr2021`.

Parameter Files
---------------

QES-Winds is configured through an XML parameter file. Each top-level
element maps to a model section described below (except
``turbParams``, which is documented in QES-Turb).

.. code:: xml

   <QESWindsParameters>
       <simulationParameters>
           <!-- HERE COMES THE SIMULATION PARAMETERS -->
       </simulationParameters>

       <metParams>
           <!-- HERE COMES THE MET PARAMETERS -->
       </metParams>

       <hrrrInput>
           <!-- HERE COMES THE HRRR DOWNSCALING PARAMETERS (OPTIONAL) -->
       </hrrrInput>

       <buildingsParams>
           <!-- HERE COMES THE BUILDING PARAMETERS -->
       </buildingsParams>

       <vegetationParams>
           <!-- HERE COMES THE VEGETATION PARAMETERS -->
       </vegetationParams>

       <turbParams>
           <!-- HERE COMES THE TURBULENCE PARAMETERS -->
       </turbParams>

       <fileOptions>
           <!-- HERE COMES THE FILE PARAMETERS -->
       </fileOptions>
   </QESWindsParameters>

QES-Winds Domain (simulationParameters)
---------------------------------------

Every simulation begins by defining the computational domain: the number
of cells in the :math:`x`, :math:`y`, and :math:`z` directions and the
corresponding cell sizes in the XML input file.

Basic Parameters
~~~~~~~~~~~~~~~~

Domain size and resolution are set under ``simulationParameters``. The
example below defines a :math:`2` km by :math:`2` km by :math:`200` m
domain at :math:`2` m resolution in each direction:

.. code:: xml

   <simulationParameters>
       <!-- Number of cells in x,y and z directions-->
       <domain> 1000 1000 100 </domain>
       <!-- Mesh resolution (meters)-->
       <cellSize> 2.0 2.0 2.0 </cellSize>
       <!-- vertical stretching (0-uniform grid (default), 1-custom grid)-->
       <verticalStretching> 0 </verticalStretching>
       <!-- Number of time steps-->
       <totalTimeIncrements> 1 </totalTimeIncrements>

       <!-- ... -->
   </simulationParameters>

Note that ``verticalStretching`` is currently under development.
``totalTimeIncrements`` sets how many time instances are run, assuming
matching sensor times are provided in ``metParams``. Setting it to
``0`` lets the program choose the number of time instances from the
available inputs.

Halo Region
~~~~~~~~~~~

If a building or terrain feature intersects a domain boundary, the near-
boundary wind field cannot be represented correctly. Buffer zones
(halos) can be added when a DEM or ESRI shapefile is read so that solid
features remain inset from the edges. The figure below illustrates the
halo around a DEM or shapefile extent.

.. figure:: images/domain_halo.png
   :name: fig:domain_halo
   :width: 11cm

   **Halo region around the QES domain.** Buffer zones are added on
   each side of a DEM or shapefile so solid features do not coincide
   with domain boundaries.

Halo lengths in the :math:`x` and :math:`y` directions are set with
``halo_x`` and ``halo_y`` under ``simulationParameters``. The domain
extents (:math:`nx\cdot dx` and :math:`ny\cdot dy`) must be at least as
large as the DEM or shapefile extent plus twice the corresponding halo
length.

.. code:: xml

   <simulationParameters>
       <!-- Halo region added to x-direction of domain (at the beginning and the end of domain) (meters)-->
       <halo_x> 20.0 </halo_x>
       <!-- Halo region added to y-direction of domain (at the beginning and the end of domain) (meters)-->
       <halo_y> 30.0 </halo_y>
       
       <!-- ... -->
   </simulationParameters>

Digital Elevation Model (DEM)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

QES-Winds is designed to ingest commonly available terrain and building
geometry datasets. This section describes DEM-based terrain input.

Terrain Features
^^^^^^^^^^^^^^^^

Using the Geospatial Data Abstraction Library (GDAL;
https://www.gdal.org), QES-Winds loads georeferenced terrain so that
simulations can include hills, valleys, and mountains through Digital
Elevation Model (DEM) files.

As an example, a DEM of Askervein Hill—an isolated hill in Scotland with
available field measurements
:cite:`taylor1987askervein,mickle1988askervein`—was loaded without
complex-terrain flow parameterizations. The dataset spans
:math:`6023.43` m by :math:`6023.43` m, and the hill is approximately
:math:`124` m tall. The figure below shows cell-type contours for this
case and demonstrates DEM ingestion and processing. Cell type
:math:`1` (blue) denotes fluid cells and :math:`2` (red) denotes terrain
cells.

.. figure:: images/askervein.png
   :name: fig:askervein

   **Askervein Hill DEM cell types.** (a) Vertical plane at
   :math:`y=3000` m. (b) Horizontal plane at :math:`z=20` m. Blue
   (:math:`1`) marks air cells; red (:math:`2`) marks terrain cells.

The DEM path is set with the ``DEM`` element under
``simulationParameters``:

.. code:: xml

   <simulationParameters>
       <!-- Address to DEM location-->
       <DEM>../scratch/DEM/askervein.tif</DEM>
       
       <!-- ... -->
   </simulationParameters>

Process Part of DEM
^^^^^^^^^^^^^^^^^^^

Large DEM files can be ingested while processing only a subdomain. The
user places the QES-domain origin inside the DEM extent and sets the QES
domain size accordingly. The schematic below shows this relationship.

.. figure:: images/DEM_cut.png
   :name: fig:DEM_cut
   :width: 13cm

   **Subdomain extraction from a DEM.** The QES domain origin and size
   select the portion of the DEM that is processed.

Two options locate the QES-domain origin inside the DEM:

#. DEM-relative offsets from the bottom-left corner of the DEM file.
   Set ``originFlag`` to :math:`0` and provide distances (m) with
   ``DEMDistancex`` and ``DEMDistancey``.

   .. code:: xml

      <simulationParameters>
          <!-- Origin flag (0- DEM coordinates (default), 1- UTM coordinates) -->
          <originFlag> 0 </originFlag>
          <!-- x component (m) of origin in DEM coordinates (if originFlag = 0) -->
          <DEMDistancex> 1000.0 </DEMDistancex>
          <!-- y component (m) of origin in DEM coordinates (if originFlag = 0) -->
          <DEMDistancey> 1000.0 </DEMDistancey>
          
          <!-- ... -->
      </simulationParameters>

#. Universal Transverse Mercator (UTM) coordinates. Set ``originFlag``
   to :math:`1` and specify the origin with ``UTMx`` and ``UTMy``.

   .. code:: xml

      <simulationParameters>
          <!-- Origin flag (0- DEM coordinates (default), 1- UTM coordinates) -->
          <originFlag> 1 </originFlag>
          <!-- x component (m) of origin in UTM DEM coordinates (if originFlag = 1)-->
          <UTMx> 595469.6122881 </UTMx>
          <!-- y component (m) of origin in UTM DEM coordinates (if originFlag = 1)-->
          <UTMy> 6336281.9538635 </UTMy>
          
          <!-- ... -->
      </simulationParameters>

Mesh Type (stair-step and cut-cell)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Solid structures (buildings and topography) act as impermeable obstacles
and strongly influence the wind field. Faithfully representing their
geometry on the Cartesian grid is therefore an important part of setting
up a QES-Winds simulation. QES-Winds provides two meshing options,
selected with ``meshTypeFlag`` under ``simulationParameters``:

#. Stair-step (block) method (``meshTypeFlag = 0``, default): each cell
   is classified as fully solid or fully fluid (air).
#. Cut-cell method (``meshTypeFlag = 1``): cells may be partially
   occupied by solid geometry. Face area fractions between 0 and 1 are
   incorporated into the mass-consistent solver.

The cut-cell method and the associated near-wall parameterization are
described in detail in :cite:`bozorgmehr2025cutcell`.

.. figure:: images/cutcell_vs_stairstep.png
   :name: fig:cutcell_vs_stairstep
   :width: 14cm

   **Stair-step versus cut-cell geometry.** Two-dimensional schematic of
   how each method represents a solid geometry on a Cartesian mesh.
   (a) Stair-step simplifies the geometry to steps of fully solid or
   fully air cells. (b) Cut-cell captures the actual geometry and
   retains the true fluid–solid interface through face area fractions.

Stair-step method
^^^^^^^^^^^^^^^^^

In the stair-step (or block-building) method, solid geometries are
processed by classifying each cell as fully solid or fully air. Cells
whose centers fall inside a solid are flagged as solid, and the solver
boundary-condition coefficients (:math:`e`, :math:`f`, :math:`g`,
:math:`h`, :math:`m`, and :math:`n` introduced in the Poisson / SOR
section) take values of either 0 (solid face) or 1 (fluid face). This
approach is simple, easy to implement, and computationally inexpensive,
but as the grid size increases it misses a great amount of information
about the geometry :cite:`bozorgmehr2025cutcell`.

Cut-cell method
^^^^^^^^^^^^^^^

The cut-cell method is a higher-order geometry representation that
allows cells to be part solid and part air, increasing the amount of
geometry information retained in each cell
:cite:`bozorgmehr2025cutcell`. For each cut face, QES-Winds constructs
the polygon describing the solid portion of the face, reorders the
vertices counter-clockwise, and computes an area fraction coefficient

.. math::

   A = S_{\mathrm{air}} / S_{\mathrm{face}},

where :math:`S_{\mathrm{air}}` is the air (fluid) area of the face and
:math:`S_{\mathrm{face}}` is the full face area. These area fraction
coefficients are incorporated into the mass-consistent solver as the
boundary-condition coefficients (:math:`e`, :math:`f`, :math:`g`,
:math:`h`, :math:`m`, and :math:`n`). In the stair-step method the
coefficients are either zero or one, while in the cut-cell method they
may take any value between zero and one. The updated solver is therefore
more general: the same formulation covers both geometry representations
by changing only the coefficient values
:cite:`bozorgmehr2025cutcell`.

Building footprints from ESRI shapefiles (or rectangular buildings
defined in the XML) are assumed to have vertical walls, so only the
footprint polygon is intersected with the horizontal mesh. Terrain is
treated as a continuous height field: DEM elevations are queried at cell
corners, cut cells are identified where the terrain crosses a cell, and
intersection points on each face are used to build the solid polygons.

.. figure:: images/cutcell_face_fraction.png
   :name: fig:cutcell_face_fraction
   :width: 9cm

   **Cut-face area fractions.** Solid vertices define the solid polygon
   on a cell face (:math:`S_{\mathrm{solid}}`). The remaining air area
   of the face is :math:`S_{\mathrm{air}}`, and the area fraction
   coefficient is :math:`A = S_{\mathrm{air}}/S_{\mathrm{face}}`.

Practical guidance:

* Prefer the cut-cell method when sensors or regions of interest are
  close to solid geometries, or when coarser grids must still retain
  geometric detail.
* For flow over complex terrain without terrain-specific
  parameterizations, stair-step and cut-cell results are often similar
  when sensors are far from the solid geometry (e.g., elevated
  measurements over a gentle hill) :cite:`bozorgmehr2025cutcell`.
* Cut-cell coefficient construction is more expensive than stair-step
  classification. For multi-time-step runs on a fixed geometry, the
  coefficients can be written once and reread (see below).

Select the meshing scheme with ``meshTypeFlag``:

.. code:: xml

   <simulationParameters>
       ...
       <!-- Type of meshing scheme (0-Stair step (original QES) (default), 1-Cut-cell method) -->
       <meshTypeFlag> 1 </meshTypeFlag>
       ...
   </simulationParameters>

Reading solver coefficients from file
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

By default (``readCoefficientsFlag = 0``), QES-Winds computes the solver
face coefficients during geometry processing. For cut-cell meshes this
step can dominate setup cost. When the geometry is fixed across many
time increments, coefficients may be computed once, stored in a NetCDF
file, and reread on subsequent runs.

.. code:: xml

   <simulationParameters>
       ...
       <!-- Reading solver coefficients flag (0-calculate coefficients (default), 1-read coefficients from the file) -->
       <readCoefficientsFlag> 0 </readCoefficientsFlag>
       <!-- Address to coefficients file location (used when readCoefficientsFlag = 1) -->
       <!-- <COEFF>path/to/coefficients.nc</COEFF> -->
       ...
   </simulationParameters>

Near-wall (log-law) parameterization
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

QES-Winds ensures conservation of mass for the final velocity field, but
conservation of momentum is not enforced. Without additional near-
surface treatment, the resulting mass-consistent field can produce large
and unrealistic near-surface velocity gradients and surface-stress
estimates. A near-wall parameterization based on the logarithmic law
corrects the tangential velocity in the first fluid cell using the
tangential velocity in the second wall-normal cell and the aerodynamic
roughness length :math:`z_0` :cite:`bozorgmehr2025cutcell`.

When ``logLawFlag`` is set to 1, QES-Winds solves the mass-consistent
system, applies the wall log-law boundary condition to the resulting
field, and uses that corrected field as the basis for the near-wall
velocities. This is the first terrain-oriented empirical parameterization
available in QES-Winds; building wake, canyon, and related
parameterizations remain controlled separately under
``buildingsParams``.

Enable the parameterization with ``logLawFlag``:

.. code:: xml

   <simulationParameters>
       ...
       <!-- Log Law flag to apply the log law (0-off (default), 1-on) -->
       <logLawFlag> 1 </logLawFlag>
       ...
   </simulationParameters>

Initial Wind Field (metParams)
------------------------------

QES-Winds initializes the wind field from one or more sensors. Here a
sensor is a measured wind speed and direction at a point, or a full
vertical profile. When only a single-height measurement is available,
the user selects the profile type used to construct the vertical
distribution. Three analytical profile options are available:

#. a logarithmic profile :cite:`favaloro2008toward`:

   .. math::

      \label{eq:log_law}
      u_{log}(z) = u_{ref}\cdot\frac{\ln(z/z_0)}{\ln(z_{ref}/z_0)}

   where :math:`u_{ref}` is the measured velocity at measured height
   :math:`z_{ref}`, :math:`z_0` is the surface roughness.

#. a power law profile :cite:`favaloro2008toward`:

   .. math::

      \label{eq:power_law}
      u_{pow}(z) = u_{ref}\cdot(z/z_{ref})^{p}

   where :math:`u_{ref}` is the measured velocity at measured height
   :math:`z_{ref}`, :math:`p` is the power law exponent.

#. an urban canopy profile :cite:`favaloro2008toward,pardyjak2008near`:

   .. math::

      \label{eq:urban_canopy_low}
      u_{uc}(z)=\begin{cases}
      u_H\cdot\exp(\alpha(\frac{z}{H}-1)) & \text{if } z\leq H\\
      \frac{u_*}{\kappa}\cdot \ln(\frac{z-d}{z_0}) & \text{if } z > H.
      \end{cases}

   The profile is split at canopy height :math:`H`. Using the reference
   speed :math:`u_{ref}` at height :math:`z_{ref}` and the attenuation
   coefficient :math:`\alpha`, a bisection procedure determines the zero-
   plane displacement :math:`d`, the canopy-top speed :math:`u_H`, and
   the friction velocity :math:`u_*`. Below :math:`H` the profile is
   exponential and matches :math:`u_H` at the canopy top; above :math:`H`
   it is logarithmic in :math:`u_*` and :math:`d`, with von Kármán
   constant :math:`\kappa \sim 0.4`.

The figure below compares the three analytical profiles used to build
the initial wind field.

.. figure:: images/VelocityProfiles.png
   :name: fig:VelocityProfiles

   **Initial-profile options.** (1) Logarithmic. (2) Power law. (3)
   Urban canopy.

With a single sensor, that profile is applied uniformly across the
domain. With multiple sensors, QES-Winds uses a two-dimensional Barnes
interpolation scheme :cite:`koch1983interactive,booth2012validation` to
blend velocity components at each height from distance-weighted sensor
contributions.

.. _`sec:sensor_xml`:

XML Setup
~~~~~~~~~

Sensor information can be supplied in two ways:

#. Inline sensors under ``metParams``, each enclosed in a ``sensor``
   block. An example is:

   .. code:: xml

      <!-- Meteorological parameters -->
      <metParams>
          <!-- Distribution of surface roughness for domain (0-uniform (default), 1-custom -->
          <z0_domain_flag> 0 </z0_domain_flag>                    
          
          <!-- Define a sensor -->  
          <sensor>
              <!-- Sensor site coordinate system (1=QES (default), 2=UTM, 3=Lat/Lon) -->      
              <site_coord_flag> 1 </site_coord_flag>          
              <site_xcoord> 100.0  </site_xcoord>         
              <site_ycoord> 140.0 </site_ycoord> 
              
              <!-- Start of timestep information for a sensor -->
              <timeSeries>            
                  <timeStamp>2003-07-23T23:00:00</timeStamp>                  
                  <boundaryLayerFlag> 1 </boundaryLayerFlag>  
                  <siteZ0> 0.1 </siteZ0>          
                  <reciprocal> 0.0 </reciprocal>  
                  <height> 10.0 </height>         
                  <speed> 5.0 </speed>            
                  <direction> 270.0 </direction>  
              </timeSeries>
          </sensor>
      </metParams>    

   Multiple sensors may be listed, each in its own ``sensor`` block.

#. External sensor files. Point to each file with ``sensorName``:

   .. code:: xml

      <metParams>
          <!-- Distribution of surface roughness for domain (0-uniform (default), 1-custom -->
          <z0_domain_flag> 0 </z0_domain_flag>
          <!-- Name of the sensor file with information for the sensor included -->
          <sensorName>../data/InputFiles/sensor.xml</sensorName>
      </metParams>

   An example of the sensor file is presented below:

   .. code:: xml

      <sensor>
          <!-- Sensor site coordinate system (1=QES (default), 2=UTM, 3=Lat/Lon) --> 
          <site_coord_flag> 1 </site_coord_flag>      
          <site_xcoord> 590.0  </site_xcoord>         
          <site_ycoord> 1.0 </site_ycoord>            

          <!-- Start of timestep information for a sensor -->
          <timeSeries>
              <timeStamp>2003-07-23T23:00:00</timeStamp>      
              <boundaryLayerFlag> 3 </boundaryLayerFlag>  
              <siteZ0> 0.3 </siteZ0> 
              <reciprocal> 0.0 </reciprocal>
              <height> 17.23 </height>                
              <speed> 5.15 </speed>                   
              <direction> 153.83 </direction>             
              <canopyHeight> 10.1 </canopyHeight>
              <attenuationCoefficient> 2.41 </attenuationCoefficient>
          </timeSeries>

          <!-- ... -->
      </sensor>

   Multiple sensors may each use a separate XML file.

Sensor location is specified next. Three coordinate systems are
supported:

#. Local QES-domain coordinates.

   .. code:: xml

      <sensor>
          <!-- Sensor site coordinate system (1=QES (default), 2=UTM, 3=Lat/Lon) -->
          <site_coord_flag> 1 </site_coord_flag>
          <!-- x component of site location in QES domain (m) (if site_coord_flag = 1) -->
          <site_xcoord> 1.0  </site_xcoord>
          <!-- y component of site location in QES domain (m) (if site_coord_flag = 1)-->
          <site_ycoord> 1.0 </site_ycoord>
          
          <!-- ... -->
      </sensor>

#. UTM coordinates.

   .. code:: xml

      <sensor>
          <!-- Sensor site coordinate system (1=QES (default), 2=UTM, 3=Lat/Lon) -->
          <site_coord_flag> 2 </site_coord_flag>
          <!-- x components of site coordinate in UTM -->
          <site_UTM_x> 634175 </site_UTM_x>
          <!-- y components of site coordinate in UTM-->
          <site_UTM_y> 3925362 </site_UTM_y>
          <!-- UTM zone of the sensor site -->
          <site_UTM_zone> 14 </site_UTM_zone>
          
          <!-- ... -->
      </sensor>

   The computational-domain origin must also be defined in UTM:

   .. code:: xml

      <simulationParameters>
          <!-- x component (m) of origin in UTM -->
          <UTMx> 634173 </UTMx>
          <!-- y component (m) of origin in UTM -->
          <UTMy> 3925360 </UTMy>
          <!-- UTM zone that domain located -->
          <UTMZone> 14 </UTMZone>
      </simulationParameters>

#. Latitude and longitude.

   .. code:: xml

      <sensor>
          <!-- Sensor site coordinate system (1=QES (default), 2=UTM, 3=Lat/Lon) -->
          <site_coord_flag> 3 </site_coord_flag>
          <!-- Latitude of the sensor site -->
          <site_lat> 35.46270 </site_lat>
          <!-- Longitude of the sensor site -->
          <site_lon> -97.52130 </site_lon>
          
          <!-- ... -->
      </sensor>

   As with UTM sensors, the domain origin must be specified in UTM:

   .. code:: xml

      <simulationParameters>
          <!-- x component (m) of origin in UTM -->
          <UTMx> 634173 </UTMx>
          <!-- y component (m) of origin in UTM -->
          <UTMy> 3925360 </UTMy>
          <!-- UTM zone that domain located -->
          <UTMZone> 14 </UTMZone>
      </simulationParameters>

Profile type is chosen per time step inside ``timeSeries``. Four input
profiles are available:

#. Logarithmic velocity profile:

   .. code:: xml

      <!-- Start of timestep information for a sensor -->
      <timeSeries>
          <!-- time of the current data input -->
          <timeStamp>2003-07-23T23:00:00</timeStamp>      
          <!-- Site BL flag (1-log (default), 2-exp, 3-urban canopy, 4-data entry) -->
          <boundaryLayerFlag> 1 </boundaryLayerFlag>
          <!-- Site surface roughness -->
          <siteZ0> 0.1 </siteZ0>
          <!-- Reciprocal Monin-Obukhov Length (1/m) -->
          <reciprocal> 0.0 </reciprocal>
          <!-- Height of the sensor -->
          <height> 20.0 </height>
          <!-- Measured speed at the sensor height -->
          <speed> 5.0 </speed>
          <!-- Wind direction of sensor -->
          <direction> 270.0 </direction>
      </timeSeries>

#. Exponential (power law) velocity profile:

   .. code:: xml

      <!-- Start of timestep information for a sensor -->
      <timeSeries>
          <!-- time of the current data input -->
          <timeStamp>2003-07-23T23:00:00</timeStamp>  
          <!-- Site BL flag (1-log (default), 2-exp, 3-urban canopy, 4-data entry) -->
          <boundaryLayerFlag> 2 </boundaryLayerFlag>
          <!-- Site exponent (using z0 variable) -->
          <siteZ0> 0.1 </siteZ0>
          <!-- Reciprocal Monin-Obukhov Length (1/m) -->
          <reciprocal> 0.0 </reciprocal>
          <!-- Height of the sensor -->
          <height> 20.0 </height>
          <!-- Measured speed at the sensor height -->
          <speed> 5.0 </speed>
          <!-- Wind direction of sensor -->
          <direction> 270.0 </direction>
      </timeSeries>

#. Urban canopy velocity profile:

   .. code:: xml

      <!-- Start of timestep information for a sensor -->
      <timeSeries>
          <!-- time of the current data input -->
          <timeStamp>2003-07-23T23:00:00</timeStamp>  
          <!-- Site BL flag (1-log (default), 2-exp, 3-urban canopy, 4-data entry) -->
          <boundaryLayerFlag> 3 </boundaryLayerFlag>
          <!-- Site z0 -->
          <siteZ0> 0.1 </siteZ0>
          <!-- Reciprocal Monin-Obukhov Length (1/m) -->
          <reciprocal> 0.0 </reciprocal>
          <!-- Height of the sensor -->
          <height> 20.0 </height>
          <!-- Measured speed at the sensor height -->
          <speed> 5.0 </speed>
          <!-- Wind direction of sensor -->
          <direction> 270.0 </direction>
          <!-- Height of the canopy -->
          <canopyHeight> 10.0 </canopyHeight>
          <!-- attenuation coefficient -->
          <attenuationCoefficient> 1.0 </attenuationCoefficient>
      </timeSeries>

#. Data entry of the profile from an experimental tower with multiple
   sensors or from a numerical mesoscale weather prediction model like
   WRF :cite:`powers2017weather`:

   .. code:: xml

      <!-- Start of timestep information for a sensor -->
      <timeSeries>
          <!-- time of the current data input -->
          <timeStamp>2003-07-23T23:00:00</timeStamp>  
          <!-- Site BL flag (1-log, 2-exp, 3-urban canopy, 4-data entry) -->
          <boundaryLayerFlag> 4 </boundaryLayerFlag>
          <!-- Site z0 -->
          <siteZ0> 0.1 </siteZ0>
          <!-- Reciprocal Monin-Obukhov Length (1/m) -->
          <reciprocal> 0.0 </reciprocal>
          <!-- Height of the sensor -->
          <height> 30.7015 </height>
          <height> 74.4169 </height>
          <height> 144.644 </height>
          <height> 197.455 </height>
          <height> 268.468 </height>
          <!-- Measured speed at the sensor height -->
          <speed> 2.56922 </speed>
          <speed> 2.55532 </speed>
          <speed> 2.33319 </speed>
          <speed> 2.16058 </speed>
          <speed> 1.98843 </speed>
          <!-- Wind direction of sensor -->
          <direction> 323.283 </direction>
          <direction> 327.377 </direction>
          <direction> 332.676 </direction>
          <direction> 337.649 </direction>
          <direction> 344.273 </direction>
      </timeSeries>

HRRR Downscaling (hrrrInput)
----------------------------

Real-time, high-resolution near-surface wind fields are needed for
applications such as urban air quality, agricultural dispersion, and
wildfire-spread modeling, but full dynamic downscaling at microscale
resolution remains expensive over large domains. QES-Winds can
downscale mesoscale numerical weather prediction (NWP) fields by using
them to construct the initial wind field on a finer DEM-based mesh and
then applying the mass-consistent solver.

The High-Resolution Rapid Refresh (HRRR) model provides hourly CONUS
analyses and forecasts at approximately :math:`3` km horizontal
resolution. Through the optional ``hrrrInput`` block, QES-Winds reads a
preprocessed HRRR NetCDF file, locates HRRR grid points inside the QES-Winds
domain, builds vertical profiles at those points, interpolates them onto
the finer QES-Winds mesh (with a terrain-following treatment in the surface
layer), optionally applies atmospheric-stability corrections, and solves
for a divergence-free wind field. An evaluation of this workflow over
complex terrain is presented in :cite:`bozorgmehr2025hrrr`.

.. figure:: images/hrrr_downscaling_workflow.png
   :name: fig:hrrr_workflow
   :width: 17cm

   **HRRR-to-QES-Winds downscaling workflow.** Preprocess HRRR fields to
   NetCDF, define a UTM-aligned QES-Winds domain with a DEM, interpolate HRRR
   profiles onto the QES-Winds mesh, and apply the mass-consistent solver.

Required inputs
~~~~~~~~~~~~~~~

A typical HRRR-driven setup needs:

#. A Digital Elevation Model (``DEM``) providing the terrain height
   field for the QES-Winds domain.
#. A UTM-consistent domain origin (``UTMx``, ``UTMy``, ``UTMZone``, and
   related flags under ``simulationParameters``). HRRR
   latitude/longitude points are converted to UTM so that points falling
   inside the QES-Winds domain can be selected for initialization.
#. A preprocessed HRRR NetCDF file pointed to by ``HRRRFile``.
#. A number of time increments (``totalTimeIncrements``) consistent with
   the HRRR times retained in that file (or ``0`` to let QES-Winds decide from
   the available inputs).

When ``hrrrInput`` is present, QES-Winds creates virtual sensors from
the HRRR points inside the domain. Explicit ``sensor`` entries under
``metParams`` are then not required for the HRRR-driven initialization.
For complex terrain, cut-cell geometry representation can be requested
with ``meshTypeFlag = 1`` so that terrain is represented with partial
cells rather than a pure stair-step surface.

HRRR NetCDF fields
^^^^^^^^^^^^^^^^^^

QES-Winds expects a NetCDF product in which HRRR variables have already
been extracted and renamed to a fixed set of names. At minimum the file
provides coordinates (``time``, ``x``, ``y``, ``latitude``,
``longitude``) and the fields used to build near-surface profiles and
optional stability information, including:

* ``UGRD_10maboveground``, ``VGRD_10maboveground`` — 10 m wind components
* ``SFCR_surface`` — surface roughness length
* ``DSWRF_surface``, ``TCDC_entireatmosphere`` — shortwave radiation and
  total cloud cover (Pasquill–Gifford pathway)
* ``SHTFL_surface``, ``FRICV_surface``, ``TMP_surface`` — sensible heat
  flux, friction velocity, and surface temperature (Obukhov-length
  pathway)
* ``HPBL_surface`` — planetary boundary-layer height
* ``UGRD_925mb`` / ``VGRD_925mb``, ``UGRD_850mb`` / ``VGRD_850mb``, and
  ``UGRD_700mb`` / ``VGRD_700mb`` — winds used to construct the profile
  above the surface layer

.. note::

   QES-Winds does not ingest raw HRRR GRIB2 files directly. The
   preprocessing step that builds the NetCDF file is performed outside
   the solver. HRRR winds are stored as grid-relative components on the
   Lambert conformal conic HRRR grid. Before use in QES-Winds they are
   first rotated to earth-relative (true-north) components and then
   rotated into the local UTM grid-east / grid-north orientation used by
   the QES-Winds domain :cite:`bozorgmehr2025hrrr`.

Interpolation schemes
~~~~~~~~~~~~~~~~~~~~~

HRRR provides vertical wind information at approximately :math:`3` km
spacing. On a finer QES-Winds mesh, those HRRR-point profiles must be
interpolated horizontally to construct the initial wind field. Three
horizontal initialization methods are available through
``interpolationScheme``. All three operate on the HRRR-derived profiles
and use a terrain-following modification in the atmospheric surface
layer so that contributing profiles are sampled at a common height above
local ground before being interpolated horizontally
:cite:`bozorgmehr2025hrrr`.

Barnes interpolation (``interpolationScheme = 0``, default)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

QES-Winds uses a modified two-dimensional Barnes scheme
:cite:`koch1983interactive` to blend HRRR-point profiles onto each
horizontal level of the QES-Winds mesh. The method is the same family of
interpolation already used for multiple meteorological sensors under
``metParams``, extended with the terrain-following sampling described
below. For simulations with a large number of HRRR points (sensors) and
a large computational domain, the Barnes scheme becomes computationally
expensive and time-consuming.

.. figure:: images/hrrr_barnes_schematic.png
   :name: fig:hrrr_barnes
   :width: 14cm

   **Barnes interpolation schematic.** A QES-Winds cell (black square)
   and nearby HRRR points (orange) are shown with dashed HRRR grid
   lines. Blue segments illustrate distances :math:`d` from selected
   HRRR points to the QES-Winds cell center; weights decrease with
   :math:`d` :cite:`bozorgmehr2025hrrr`.

Nearest HRRR point (``interpolationScheme = 1``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

No horizontal interpolation is applied. Each QES-Winds column inherits the
vertical profile of the nearest HRRR point (after terrain-following
vertical adjustment). The method is fast and useful for isolating the
effect of interpolation, but the resulting initial field is spatially
discontinuous where neighboring QES-Winds columns switch from one nearest
HRRR point to another.

Bilinear interpolation (``interpolationScheme = 2``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Bilinear interpolation reconstructs the horizontal wind at each QES-Winds
location from the four surrounding HRRR points. Only those four
neighbors enter the calculation, so the method is much faster than
Barnes interpolation when many HRRR points are present, while remaining
spatially smooth. Intermediate points :math:`R_1` and :math:`R_2` are
formed along the HRRR-cell edges that bracket the QES-Winds target in
:math:`x`, after which the wind is interpolated in :math:`y` between
:math:`R_1` and :math:`R_2` :cite:`bozorgmehr2025hrrr`.

.. figure:: images/hrrr_bilinear_schematic.png
   :name: fig:hrrr_bilinear
   :width: 14cm

   **Bilinear interpolation schematic.** A QES-Winds cell (black) lies
   inside a tilted HRRR cell defined by four surrounding HRRR points
   (orange). Intermediate points :math:`R_1` and :math:`R_2` (blue) are
   used to interpolate the initial wind components to the QES-Winds target
   :cite:`bozorgmehr2025hrrr`.

Terrain-following modification
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Conventional horizontal interpolation at a fixed absolute elevation can
sample contributing HRRR profiles at very different heights above local
ground when terrain varies between the HRRR mesh and the QES-Winds DEM. When
HRRR terrain lies below the target, fixed-elevation sampling can draw
from too high in the HRRR profiles; when HRRR terrain lies above the
target, the fixed elevation may fall below the HRRR terrain and yield
zero contributing velocity. The terrain-following modification evaluates
contributing profiles at a common height above local ground within the
estimated atmospheric surface layer and only reverts to fixed-elevation
interpolation above that layer :cite:`bozorgmehr2025hrrr`.

.. figure:: images/hrrr_terrain_following.png
   :name: fig:hrrr_terrain_following
   :width: 17cm

   **Fixed-elevation versus terrain-following sampling** for a target
   cell at a fixed height AGL. (a, c) Fixed-elevation interpolation when
   HRRR terrain is below or above the target. (b, d) Terrain-following
   interpolation using a common AGL height. Orange and blue denote HRRR
   and target-cell profiles; black, purple, and green mark the fixed
   elevation, AGL sampling plane, and atmospheric-surface-layer top
   (schematic; not to scale) :cite:`bozorgmehr2025hrrr`.

Atmospheric stability
~~~~~~~~~~~~~~~~~~~~~

By default, HRRR-driven profiles are constructed without stability
corrections (neutral logarithmic profiles; ``stabilityClasses = 0``).
Two optional pathways add non-neutral effects through the stability
correction function :math:`\psi` in the logarithmic wind profile.

Pasquill–Gifford classes (``stabilityClasses = 1``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

QES-Winds estimates a Pasquill–Gifford stability class at each HRRR
point from near-surface wind speed together with daytime insolation
(``DSWRF_surface``) or nighttime cloud cover
(``TCDC_entireatmosphere``). The class is mapped to an Obukhov length
:math:`L`, which then enters the stability-corrected logarithmic
profile :cite:`bozorgmehr2025hrrr`.

Monin–Obukhov length from surface fluxes (``stabilityClasses = 2``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Alternatively, :math:`L` is computed directly from HRRR surface fluxes
and related fields (sensible heat flux, friction velocity, and surface
temperature). This pathway bypasses the categorical Pasquill–Gifford
tables when the required flux fields are available in the NetCDF file.

XML setup
~~~~~~~~~

The HRRR block is defined at the top level of the QES-Winds XML file
(sibling to ``metParams`` and ``simulationParameters``). An example
configuration is:

.. code:: xml

   <QESWindsParameters>
       <simulationParameters>
           <DEM>../../scratch/Yakima_valley_mod.tif</DEM>
           <domain>700 800 320</domain>
           <cellSize>100.0 100.0 5.0</cellSize>
           <totalTimeIncrements>247</totalTimeIncrements>
           <meshTypeFlag>1</meshTypeFlag>
           <UTMx>658000</UTMx>
           <UTMy>5110000</UTMy>
           <UTMZone>10</UTMZone>
           <!-- ... -->
       </simulationParameters>

       <metParams>
           <z0_domain_flag>0</z0_domain_flag>
           <!-- Sensors are created automatically from HRRR points when hrrrInput is present -->
       </metParams>

       <hrrrInput>
           <!-- Path to the preprocessed HRRR NetCDF file -->
           <HRRRFile>../../scratch/Sep_2020_3.nc</HRRRFile>
           <!-- Interpolation scheme for initial guess field
                (0-Barnes Scheme (default), 1-Nearest site, 2-Bilinear interpolation) -->
           <interpolationScheme>2</interpolationScheme>
           <!-- Defining method for stability classes
                (0-No stability (default), 1-Pasquill-Gifford classes,
                 2-Monin-Obukhov length (using surface fluxes)) -->
           <stabilityClasses>0</stabilityClasses>
       </hrrrInput>
   </QESWindsParameters>

Recommended practice
~~~~~~~~~~~~~~~~~~~~

* Provide a DEM that captures the terrain features of interest for the
  QES-Winds domain; the DEM resolution need not equal the QES-Winds mesh spacing.
* Prefer ``interpolationScheme = 2`` (bilinear) when many HRRR points
  fall inside the domain, because only four neighbors are used at each
  target location.
* Use ``stabilityClasses`` to select neutral profiles or one of the
  optional stability pathways as appropriate for the application.
* For complex terrain, request cut-cell geometry with
  ``meshTypeFlag = 1``.
* For theory, interpolation details, and evaluation against tower
  observations, see :cite:`bozorgmehr2025hrrr`.

Building Parameters (buildingsParams)
-------------------------------------

QES-Winds solves only a mass-conservation problem, so the unmodified
solution behaves like a potential flow and lacks shear-driven features.
Empirical building parameterizations, based on experiments and higher-
order simulations :cite:`singh2008evaluation,brown2013quic`, are
therefore applied to regions around buildings (upwind cavities, wakes,
street canyons, rooftops, and sidewalls). This section summarizes those
options and their effect on the wind field.

.. code:: xml

   <buildingsParams>
       <!-- Address to shapefile location-->
       <SHPFile>SaltLakeCity/slc_cut.shp</SHPFile>
       <!-- Name of building layer in shapefile-->
       <SHPBuildingLayer>slc_cut</SHPBuildingLayer>
       <!-- Name of building height field in shapefile -->
       <SHPHeightField>MEANHEIGHT</SHPHeightField>
       <!-- Height factor multiplied by the building height in the shapefile (default = 1.0)-->
       <heightFactor> 1.0 </heightFactor>

       <wallRoughness>0.01</wallRoughness>

       <!-- Upwind cavity flag (0-none, 1-Rockle, 2-MVP (default), 3-HMVP) -->
       <upwindCavityFlag> 2 </upwindCavityFlag>
       <!-- Wake flag (0-none, 1-Rockle, 2-Modified Rockle (default), 3-Area Scaled) -->
       <wakeFlag> 2 </wakeFlag>
       <!-- Street canyon flag (0-none, 1-Roeckle w/ Fackrel (default)) -->
       <streetCanyonFlag> 1 </streetCanyonFlag>
       <!-- Rooftop flag (0-none, 1-log profile (default), 2-vortex) -->
       <rooftopFlag> 1 </rooftopFlag>
       <!-- Sidewall flag (0-off, 1-on (default)) -->
       <sidewallFlag> 1 </sidewallFlag>
       <!--Street intersection flag (0-off (default), 1-on) -->
       <streetIntersectionFlag> 0 </streetIntersectionFlag>
       <!-- High-rise flag (0-off (default), 1-on) -->
       <highRiseFlag> 0 </highRiseFlag>
   </buildingsParams>

Automated City Building
~~~~~~~~~~~~~~~~~~~~~~~

QES-Winds can load ESRI shapefiles through GDAL. After footprints and
heights are read, polygon buildings are created and the selected
parameterizations are applied. The figure below shows the Oklahoma City
Central Business District (CBD) shapefile from the JU2003 campaign
:cite:`allwine2006joint`, visualized in QGIS (https://qgis.org).

.. figure:: images/OKC.png
   :name: fig:OKC_shp
   :width: 11cm

   **Oklahoma City CBD building shapefile** from the JU2003 campaign
   :cite:`allwine2006joint`, plotted in QGIS.

The corresponding QES cell-type field at :math:`z=3` m confirms shapefile
ingestion. Cell type :math:`0` (blue) marks building cells and
:math:`1` (red) marks air cells.

.. figure:: images/oklahoma_z_3_icell.png
   :name: fig:OKC_icell
   :width: 11cm

   **Oklahoma City cell types** in a horizontal plane at :math:`z=3` m.
   Blue (:math:`0`) denotes buildings; red (:math:`1`) denotes air.

The shapefile path, building layer name, and optional height scaling are
set under ``buildingsParams``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Address to shapefile location-->
       <SHP>../data/GISFiles/OKCSmallDomain/OKCSmallDomainJU2003.shp</SHP>
       <SHPBuildingLayer>OKCSmallDomainJU2003</SHPBuildingLayer>
       <!-- Height factor multiplied by the building height in the shapefile (default = 1.0)-->
       <heightFactor> 1.0 </heightFactor>
       ...
   <buildingsParams>

.. _`sec:building`:

Import Building From XML
~~~~~~~~~~~~~~~~~~~~~~~~

Buildings can also be defined directly in the XML file instead of through
a shapefile. Rectangular buildings are currently supported. Required
inputs are height, base height, length, width, the corner closest to the
domain origin, and the rotation angle. The example below places a
:math:`40` m tall, :math:`20` m by :math:`20` m building with base height
:math:`0` m, corner at :math:`(90,90)` m, and :math:`0^{\circ}` rotation
relative to north–south. Wall roughness is set to :math:`0.01` m.

.. code:: xml

   <buildingsParams>
       ...
       <wallRoughness> 0.01 </wallRoughness>
       <rectangularBuilding>
           <height> 40.0 </height>
           <baseHeight> 0 </baseHeight>
           <xStart> 90.0 </xStart>
           <yStart> 90.0 </yStart>
           <length> 20.0 </length>
           <width> 20.0 </width>
           <buildingRotation> 0.0 </buildingRotation>
       </rectangularBuilding>
       ...
   <buildingsParams>

Upwind Cavity
~~~~~~~~~~~~~

The upwind-cavity parameterization represents stagnation and
displacement upstream of a building
:cite:`nelson20085,bagal2004improved,gowardhan2010evaluation`. QES-Winds
offers three variants.

The first follows Röckle :cite:`rockle1990bestimmung` and Kaplan and
Dinar :cite:`kaplan1996lagrangian`. An ellipsoid defines the
displacement zone ahead of the building. Its streamwise length
:math:`L_F` is:

.. math::

   \frac{L_F}{H}=\frac{2(W / H)}{1+0.8 W / H}
   \label{eq:lf}

The shape of the ellipsoid is estimated by:

.. math::

   \frac{X^{2}}{L_F^{2}\left(1-(Z / 0.6 H)^{2}\right)}+\frac{Y^{2}}{W^{2}}=1
   \label{eq:upwind}

where :math:`L`, :math:`H`, and :math:`W` are the building length, height,
and width, respectively. Velocities inside the displacement zone are set
to zero. The figures below show the Röckle upwind region and the
resulting initial and final fields for a rectangular building whose
initial guess uses a single logarithmic sensor.

.. figure:: images/upwind_y_100_1.png
   :name: fig:upwind_rockle_y

   **Röckle upwind cavity** in a vertical plane at :math:`y=100` m.
   (a) Region of influence. (b) Initial velocity. (c) Final velocity.

.. figure:: images/upwind_z_5_1.png
   :name: fig:upwind_rockle_z

   **Röckle upwind cavity** in a horizontal plane at :math:`z=5` m.
   (a) Region of influence. (b) Initial velocity. (c) Final velocity.

The second option is the Modified Vortex Parameterization (MVP) of Bagal
et al. :cite:`bagal2004improved`. The displacement length :math:`L_F`
uses the expression below. MVP defines two nested ellipsoids: velocities
are reduced to :math:`40\%` of their initial values in the outer ellipsoid
and set to zero in the inner region :cite:`nelson20085`. Both ellipsoids
extend to :math:`0.6` of the building height.

.. math::

   \frac{L_F}{H}=\frac{1.5(W / H)}{1+0.8 W / H}
   \label{eq:lf_MVP}

where :math:`L`, :math:`H`, and :math:`W` are the building length, height,
and width, respectively. Example MVP fields are shown below.

.. figure:: images/upwind_y_100_2.png
   :name: fig:upwind_mvp_y

   **MVP upwind cavity** in a vertical plane at :math:`y=100` m. (a)
   Region of influence. (b) Initial velocity. (c) Final velocity.

.. figure:: images/upwind_z_5_2.png
   :name: fig:upwind_mvp_z

   **MVP upwind cavity** in a horizontal plane at :math:`z=5` m. (a)
   Region of influence. (b) Initial velocity. (c) Final velocity.

The third option is the high-rise MVP algorithm (HMVP), intended for tall
buildings :cite:`nelson20085`. :math:`L_F` uses the MVP expression
above. HMVP again uses two ellipsoids, but the inner region extends only
to :math:`60\%` of the minimum of building height and width. In the
outer region, velocities decrease linearly from their upwind values at
the outer surface to :math:`40\%` of the initial values at the inner
surface. Example HMVP fields are shown below.

.. figure:: images/upwind_y_100_3.png
   :name: fig:upwind_hmvp_y

   **HMVP upwind cavity** in a vertical plane at :math:`y=100` m. (a)
   Region of influence. (b) Initial velocity. (c) Final velocity.

.. figure:: images/upwind_z_5_3.png
   :name: fig:upwind_hmvp_z

   **HMVP upwind cavity** in a horizontal plane at :math:`z=5` m. (a)
   Region of influence. (b) Initial velocity. (c) Final velocity.

Select among the three upwind models with ``upwindCavityFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Upwind cavity flag (0-none, 1-Rockle, 2-MVP (default), 3-HMVP) -->
       <upwindCavityFlag> 2 </upwindCavityFlag>
       ...
   </buildingsParams>

Leeside Cavity and Far-Wake
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Leeside cavity and far-wake parameterizations
:cite:`singh2005testing,singh2006testing` are central to building-
resolving diagnostic wind models. QES-Winds uses the Röckle formulation
:cite:`rockle1990bestimmung` as extended by Kaplan and Dinar
:cite:`kaplan1996lagrangian`. Two ellipsoids define the reversed-flow
cavity and the far wake. The cavity extends to the along-wind length
:math:`L_R`:

.. math::

   \frac{L_{R}}{H}=\frac{1.8 \frac{W}{H}}{\left(\frac{L}{H}\right)^{0.3}\left(1+0.24 \frac{W}{H}\right)},
   \label{eq:Lr}

and the wake is taken to be about three cavity lengths long
(:math:`3L_R`). The local cavity length :math:`d` in the streamwise
direction follows an ellipsoid:

.. math::

   d=L_{R} \sqrt{\left(1-\left(\frac{z}{H}\right)^{2}\right)\left(1-\left(\frac{y}{W}\right)^{2}\right)}-\frac{L}{2}.
   \label{eq:d}

Finally, the velocity in the reversed cavity zone is defined using:

.. math::

   \frac{u(x, y, z)}{U(H)}=-\left(1-\left(\frac{x}{d}\right)^{2}\right)
   \label{eq:cavity}

and in the wake region, the velocity field is estimated by:

.. math::

   \frac{u(x, y, z)}{U(H)}=\left(1-\left(\frac{d}{x}\right)^{1.5}\right).
   \label{eq:wake}

where :math:`L`, :math:`H`, and :math:`W` are the building length, height,
and width, respectively; :math:`u(x,y,z)` is the local velocity;
:math:`U(H)` is the reference speed at building height; and :math:`x` is
the streamwise distance from the building. Example wake fields for a
rectangular building with a logarithmic single-sensor initial guess are
shown below.

.. figure:: images/wake_y_100_1.png
   :name: fig:wake_y

   **Röckle wake** in a vertical plane at :math:`y=100` m. (a) Region of
   influence. (b) Initial velocity. (c) Final velocity.

.. figure:: images/wake_z_5_1.png
   :name: fig:wake_z

   **Röckle wake** in a horizontal plane at :math:`z=5` m. (a) Region of
   influence. (b) Initial velocity. (c) Final velocity.

Enable the wake model with ``wakeFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Wake flag (0-none, 1-Rockle, 2-Modified Rockle (default), 3-Area Scaled) -->
       <wakeFlag> 2 </wakeFlag>
       ...
   <buildingsParams>

Street Canyon
~~~~~~~~~~~~~

The street-canyon parameterization :cite:`singh2008evaluation`
represents interaction between two closely spaced buildings. Röckle
:cite:`rockle1990bestimmung` prescribed the streamwise velocity as:

.. math::

   \frac{u(x, y, z)}{U(H)}=-\frac{x_{\mathrm{can}}}{(0.5 S)}\left(\frac{S-x_{\mathrm{can}}}{0.5 S}\right)
   \label{eq:u_can}

and the vertical component as

.. math::

   \frac{w(x, y, z)}{U(H)}=-\left|\frac{1}{2}\left(1-\frac{x_{\text {can }}}{0.5 S}\right)\right|\left(1-\frac{S-x_{\text {can }}}{0.5 S}\right).
   \label{eq:w_can}

where :math:`S` is the spacing between the buildings and
:math:`x_{\mathrm{can}}` is the distance from the leeward wall of the
upwind building.

Singh et al. :cite:`singh2008evaluation` apply the canyon model when
:math:`S < L_R` for the upwind building; otherwise the upwind building is
treated as isolated. The figures below show an example with two
:math:`20` m cubes whose closest corners lie at :math:`(90,90)` m and
:math:`(90,120)` m, initialized with a single logarithmic sensor.

.. figure:: images/street_y_100_1.png
   :name: fig:street_y

   **Street canyon** in a vertical plane at :math:`y=100` m. (a) Region
   of influence. (b) Initial velocity. (c) Final velocity.

.. figure:: images/street_z_5_1.png
   :name: fig:street_z

   **Street canyon** in a horizontal plane at :math:`z=5` m. (a) Region
   of influence. (b) Initial velocity. (c) Final velocity.

Enable the street-canyon parameterization with ``streetCanyonFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Street canyon flag (0-none, 1-Roeckle w/ Fackrel (default)) -->
       <streetCanyonFlag> 1 </streetCanyonFlag>
       ...
   <buildingsParams>

Rooftop Recirculation
~~~~~~~~~~~~~~~~~~~~~

The rooftop parameterization
:cite:`bagal2004implementation,pol2006implementation` captures
separation from the leading edge of a building. It is applied when the
incident flow is within :math:`\pm15^{\circ}` of perpendicular to the
front face. An ellipsoidal vortex of height :math:`H_c` and length
:math:`L_c` is placed above the roof; a logarithmic profile is applied
throughout that region, and the velocity is reversed in an inner
ellipsoid (region 1) of the same length and half the height.

.. math:: R=B_{\mathrm{s}}^{2 / 3} B_{l}^{1 / 3}

.. math::

   L_{\mathrm{c}}=0.9 R
   \label{eq:Lc}

.. math::

   H_{\mathrm{c}}=0.22 R
   \label{eq:Hc}

where :math:`B_s` is the smaller of building height :math:`H` and
effective width :math:`W_{\mathrm{eff}}`, :math:`B_l` is the larger of
those lengths, and :math:`R` is the vortex size scaling factor. The
figure below shows an example for a :math:`40` m cube with corner at
:math:`(90,90)` m and a logarithmic single-sensor initial guess.

.. figure:: images/rooftop_y_100_1.png
   :name: fig:rooftop_y

   **Rooftop recirculation** in a vertical plane at :math:`y=100` m.
   (a) Region of influence. (b) Initial velocity. (c) Final velocity.

Enable the parameterization with ``rooftopFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Rooftop flag (0-none, 1-log profile (default)) -->
       <rooftopFlag> 1 </rooftopFlag>
       ...
   <buildingsParams>

Sidewall Recirculation
~~~~~~~~~~~~~~~~~~~~~~

The sidewall parameterization represents edge effects along building
flanks :cite:`hayati2017comprehensive`. It is applied when a face has an
outward normal within :math:`\pm 10^{\circ}` of perpendicular to the
local wind. The vortex geometry is controlled by:

.. math:: R=B_{\mathrm{s}}^{2 / 3} B_{l}^{1 / 3}

.. math:: L_{\mathrm{c}}=0.9 R

.. math:: W_{\mathrm{c}}=0.22 R

where :math:`B_s` and :math:`B_l` are the smaller and larger of
:math:`H` and :math:`W_{\mathrm{eff}}`, :math:`R` is the vortex scaling
factor, :math:`L_c` is the downwind half-ellipse length, and
:math:`W_c` is the lateral ellipse width. Inside the recirculation zone,
velocity is reversed and scaled linearly from the near-wall reference
speed to zero at the ellipse edge. An example sidewall field is shown
below.

.. figure:: images/sidewall_z_5_1.png
   :name: fig:sidewall_z

   **Sidewall recirculation** in a horizontal plane at :math:`z=5` m.
   (a) Region of influence. (b) Initial velocity. (c) Final velocity.

Enable the algorithm with ``sidewallFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- Sidewall flag (0-off, 1-on (default)) -->
       <sidewallFlag> 1 </sidewallFlag>
       ...
   <buildingsParams>

Street Intersection
~~~~~~~~~~~~~~~~~~~

**This parameterization is under development.**

Enable it with ``streetIntersectionFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!--Street intersection flag (0-off (default), 1-on) -->
       <streetIntersectionFlag> 0 </streetIntersectionFlag>
       ...
   <buildingsParams>

High-rise Parameterization
~~~~~~~~~~~~~~~~~~~~~~~~~~

**This parameterization is under development.**

Enable it with ``highRiseFlag``:

.. code:: xml

   <buildingsParams>
       ...
       <!-- High-rise flag (0-off (default), 1-on) -->
       <highRiseFlag> 0 </highRiseFlag>
       ...
   <buildingsParams>

Vegetation Parameters (vegetationParams)
----------------------------------------

Row-organized canopy (ROC) model
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ROC model adjusts the mean wind field to account for drag in sparse,
structured row crops (e.g., grape vineyards, carrots, and some
orchards). It is comprised of several parameterizations that alter the
flow in specific regions around each row in the ROC. These zones are
pictured in Figure `1.1 <#fig:ROCmodel>`__. The ROC model is described
in detail in :cite:`ulmer2023fast`.

.. figure:: images/ROC_model_schematic.png
   :name: fig:ROCmodel
   :width: 17cm

   **Schematic of ROC model.** (a) Side view of ROC with a sparse
   understory, (b) Side view of ROC without understory space. Green
   patches indicate vegetation (or fence) where the bleed flow
   parameterization is applied. Red patches indicate the region where
   the wake parameterization is applied. The entry region is shown in
   light red, and the equilibrium and recovery regions are shown in dark
   red. Black lines behind the last row in (a) demonstrate the shape of
   the sheltering profile (sparse understory) multiplied with a
   logarithmic inlet velocity profile. The black lines in (b)
   demonstrate the no-understory version. Blue patches indicate the
   high-pressure upwind deficit (UD) zones. Dotted lines show the
   boundaries of the shear mixing zones. (c) Top-down view of the
   object-aligned coordinate system for the ROC model. The coordinate
   :math:`x'` is the streamwise distance downwind of each row, and is
   aligned with the reference wind direction and :math:`x` is the
   row-orthogonal distance from a row.

A wake model forms the basis of the ROC parameterizations. It applies a
wake from each row of vegetation separately, and the superposition of
all wakes forms the overall canopy flow. To approximate the effect of
drag from the vegetation, the initial velocities behind each row are
multiplied by a sheltering coefficient :math:`\alpha(x,y,z) \leq 1`. An
algebraic expression is prescribed for :math:`\alpha` that mimics the
shape of mean velocity profiles found behind windbreaks
:cite:`speckart2014method`. At any point in the canopy, :math:`\alpha`
contains contributions from the nearest upwind row (“local” sheltering)
and all other rows upwind of it (“non-local” sheltering). The sheltering
profile from a single row is:

.. math::

   \label{wakeAlpha}
   \alpha_r(x',z) = \frac{1-\alpha_{o}}{2}\tanh\left(1.5\frac{z-z_{szo}^{top}}{\lambda^{top}}\right) + \frac{1+\alpha_{o}}{2}

for :math:`z \geq z_{mid}`, where :math:`z_{mid}` is the vertical
midpoint of the canopy, and

.. math:: \alpha_r(x',z) = \frac{1-\alpha_{o}}{2}\tanh\left(1.5\frac{z_{szo}^{bot}-z}{\lambda^{bot}}\right) + \frac{1+\alpha_{o}}{2}

for :math:`z < z_{mid}`. The superscripts :math:`top` and :math:`bot`
refer to separate shear zones at the canopy top and understory,
respectively, and :math:`\lambda` is the thickness of a given shear
mixing layer. The shear zone thicknesses increase linearly with downwind
distance from each row (the coordinate :math:`x'` denotes the distance
from the leeward side of a row along a vector aligned with the reference
wind direction). Growth of :math:`\lambda` causes the vertical gradient
of :math:`\alpha(x',z)` to decrease with :math:`x'`, representing wake
recovery behavior. The growth rate of :math:`\lambda` (i.e., the
recovery speed) increases with background turbulence (quantified by
:math:`\sigma_w`), which causes the mixing layer to diffuse vertically.
It also increases with vegetation density; with denser vegetation, the
velocity gradient driving the growth of the mixing layer increases. The
vertical center (i.e., origin) of a given shear mixing zone is denoted
by :math:`z_{szo}`. This origin gradually drops to the ground as the
wake recovers. This movement is parameterized with experimental data
from :cite:`torkelson2022momentum`. The quantity :math:`\alpha_o` is the
aerodynamic porosity of a single row and is obtained from the leaf area
density (LAD) of the row. The aerodynamic porosity forms the primary
boundary condition of the wake parameterization.

The total sheltering behind any given row in the ROC is not simply the
product of all :math:`\alpha` terms from all upwind rows; the velocity
would approach zero for large row numbers. Instead, the ROC is
partitioned into two regions: an entry region at the windward edge of
the ROC, where momentum is lost from row to row, and an equilibrium
region, where velocities are periodically oscillating. In the
equilibrium zone, momentum is maintained from row to row as losses to
canopy drag are balanced by turbulent momentum flux from above. In the
model, these zones are delineated through different constructions of the
total sheltering. In the entry region, the total sheltering behind any
row is the product of the :math:`\alpha` terms for all rows upwind of
it. In the equilibrium region, the sheltering is the product of
:math:`\alpha` from the nearest row (the “local” row) and the rows in
the entry region only (“non-local” rows), which caps the maximum net
momentum loss within the canopy. Calculation of the number of rows in
the entry region is explained in :cite:`ulmer2023fast`.

Upwind of each row, there is a region of high pressure where momentum is
lost to form drag. In the model, a parabolic region attached to the
windward side of each row is defined in which velocities are reduced and
recirculation may occur. Within that region, a velocity deficit is
calculated based on a scaling argument that the vegetative drag term in
the mean momentum equation is of similar magnitude as the advection
term:

.. math::

   \label{UDscaling}
        C_d \cdot LAD_{avg} \cdot U^2 \sim U \frac{\partial U}{\partial x}

The velocity deficit, which originates from the :math:`\partial U`, is
subtracted from the existing wake velocities throughout the parabolic
region.

ROCs are added to a QES domain as a polygonal block, rather than as
individual rows. Polygon vertices are provided by the user and rows are
automatically generated within the block according to the user-specified
row geometry parameters (spacing, thickness, height, understory height).
The XML for adding ROCs is as follows:

.. code:: xml

   <vegetationParams>
     <vegetationParams>
           <num_canopies>1</num_canopies>
           <ROC>
               <opticalPorosity>0.197</opticalPorosity>
               <!-- Height of canopy -->
               <height>2.16</height>
               <!-- Height at which vegetation begins. Zero if the canopy extends to the ground. -->
               <understoryHeight>0.5</understoryHeight>
               <!-- Front-to-front distance between rows -->
               <rowSpacing>2.5</rowSpacing>
               <!-- Thickness of a single row. (still required for thin-fence parameterization) -->
               <rowWidth>0.5</rowWidth>
               <!-- Row angle: orientation of rows, in compass degrees -->
               <rowAngle>0</rowAngle>
               <xVertex>5</xVertex>
               <xVertex>45</xVertex>
               <xVertex>45</xVertex>
               <xVertex>5</xVertex>
               <yVertex>5</yVertex>
               <yVertex>5</yVertex>
               <yVertex>55</yVertex>
               <yVertex>55</yVertex>
               <!-- Thin fence flag: 1 for thin fence (aero. porosity = optical porosity), 2 for vegetative row (aero. por. from LAD) -->
               <thinFence>0</thinFence>
               <!-- Upstream sig_w used in wake recovery rate calculation -->
               <upstreamSigmaW>0.5187</upstreamSigmaW>
               <!-- Upstream ustar used in entry length calculation -->
               <upstreamUstar>0.5067</upstreamUstar>
               <!-- Displacement height used in row-parallel component (empirical) -->
               <displacementHeightParallel>1.42</displacementHeightParallel>
               <!-- Average LAD: vertically averaged LAD for a single row, used in upwind displacement zone drag calculation -->
               <LAD_avg>4.6418</LAD_avg>
               <!-- Effective LAD: spatially averaged LAD (as in Bailey & Stoll, 2013), a bulk drag parameter used in entry length calculation -->
               <LAD_eff>0.71736</LAD_eff>
               <!-- TKE above the canopy, used in the k-l turbulence model -->
               <tkeMax>1.9746</tkeMax>
           </ROC>
       </vegetationParams>
