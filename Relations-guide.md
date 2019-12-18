This doc may be out of date.  Master specification and guidelines can be found in [relations_spec.yaml](https://github.com/VirtualFlyBrain/curation/blob/master/records/relations_spec.yaml)

* **RELATION**: SUBJECT
   * **part of**: Name of anatomical entity (FBbt) that the depicted entity is part of.
   * **expresses**:  FlyBase Feature identifier for gene or transgene whose expression marks the depicted entity in the image being annotated.
   * **overlaps**: Name of anatomical entity (FBbt) that the depicted entity has some part in.
   * **has synaptic terminal in**: Subject must be a neuron. Name of anatomical entity (FBbt), typically a synaptic neuropil, that the depicted neuron has synaptic terminals in.
   * **has postsynaptic terminal in**: Subject must be a neuron. Name of anatomical entity (FBbt), typically a synaptic neuropil, that the depicted neuron postsynaptic terminals in.
   * **has presynaptic terminal in**: Subject must be a neuron. Name of anatomical entity (FBbt), typically a synaptic neuropil, that the depicted neuron has presynaptic terminals in.
   * **develops from**: Name of anatomical entity (FBbt) that the depicted entity develops from.