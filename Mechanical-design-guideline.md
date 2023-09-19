This wiki describes the standards and procedures for designing mechanical parts in VTEC - Lasers & Sensors

## Workflow

![Blank diagram](https://github.com/Nekotika/Mechanical_Design_Guideline/assets/90783558/6b1d0c9c-049a-415a-9443-86bd88a24cf3)

## Importance of the workflow for preservation of intellectual property:

The process of development of a mechanical project is iterative and in a way, cyclic. It is necessary to evaluate and test, as well as redesigning or returning to basics, in case the results are not favorable. After multiple iterations, anything from schematics to 3D models changes in appearance and complexity. It is important for stakeholders and investors, in particular, that the most recent version can be easily showcased. Moreover, decisions made by the design team must be justifiable at any point when looking back. To properly represent even just the major changes, it is necessary to keep each version preserved separately. That way it is always possible to return, record, and report the design process.

## Intended use:

To aid in the organization of schematics, contacts, links, and design files, a copy of this repository can serve as a template/guideline for detailed and comprehensive reporting. In the flowchart above, every time a loop is formed, returning to a previous stage, a new branch is to be made in the repository. Every new branch must contain new versions of the requirements, proposal, etc. It is advisable to highlight the changes and leave notes about them. The version that is proven to be the most adequate should be merged with the main, making it the latest development in the project.

## Specifics about the workflow:

Mechanically oriented projects tend to be quite varied in VTEC. If a mechanical extension is to be added to an optical system, it is important to provide adequate means for position adjustment and position lock. On the other hand, if the scale of the project is small and requires optical components to be placed very close to each other, stability is of utmost importance (because any deviation, even small ones, would have a larger impact on the result than in general). For that reason, it is common to develop multiple concepts when drafting the concept proposal. It is preferable to articulate and remember the different possible solutions early in the project timeline, because if a complete redesign is needed (devise a new approach) and the idea is not yet fleshed out, a lot of time could be wasted developing sub-par concepts.

To aid in the evaluation of concepts, it is essential to define clear, as well as measurable requirements. Some of the requirements may be abstract, but there must be some way to verify them, be it empirically or comparatively. To ensure this, a comprehensive test plan is essential. Not only major functions need to be tested, but also things like sustainability and repeatability. The test plan can also serve as a guide for what needs to be improved and thus it directly points towards the ideas for a redesign or next prototype.

If a 3D model is to be used directly via 3D printing or CNC manufacturing, it must be versioned properly. Any major design changes must be in a separate version. When an assembly is made, it is also crucial to check if any parts interfere with each other, or if the proper mates are used.

The last important step is ordering parts from a manufacturer. If the order includes a complicated assembly, it is advisable to discuss the purpose and arrangement of parts. Special attention must be given to tolerances and fits, in case of a small or robust assembly.
