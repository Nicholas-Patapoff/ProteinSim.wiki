Defining a molecular system is no small feat. There exists an entire field of quantum dynamics that reasearches energies of a system. If I wanted to make a protein that was connected by atoms with correct charges, fields, and models- that in itself would be a monumental feat. For this project, I decided that would be outside of its scope and instead rely on software, from [Amber](https://ambermd.org/tutorials/pengfei/index.php), which calculates bond energies and force model constants for me. 

I used tleap to build a protein (solvent free) parm7 and corresponding pdb file for import. If you are interested in what data the Parm7 and pdb files contain, I will encourage you to follow this [link](https://ambermd.org/FileFormats.php) to the correct file types.I parameterize my protiens to (insert ff model) and I built random sequences of amino acids to make it. The result from tleap is a parm7 and a pdb file I can import into my program. 

My Protein simulator does NOT support solvents as of this moment. The structure is there, but the unit cell is not entirely implemented into the program and without shake the time steps a little too small for a full system and a single GPU- so is not being utilized.

The protien simulator simulates the following forces:
* bond forces approximated harmonically
* angle forces approximated harmonically 
* Dihederal forces 
* torque forces (that come about from the Dihederal forces)
* Van der Waals forces

It does NOT do statics, although that implementation is easy enough, simply because there was the intent to hash atoms as [spacial partitions](https://en.wikipedia.org/wiki/Space_partitioning) and use that as a way to reduce the complexity from O(n^2) to O(nlog(n)) for the field forces. That has not been implemented as the unit cell needs to be implemented before that. Van der Waals forces are currently O(n^2) with the intent of also being implemented with spacial partitions. 






