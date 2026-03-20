eigenvalue_results:
	This folder contains .txt files recording the minimum and maximum 
	eigenvalues for the system matrices tested. File names indicate the 
	type of boundary conditions, and whether discontinuous or Hermite
	elements were used. Dirichlet files also contain eigenvalues of the 
	mass matrices, which are the same for both Dirichlet and Neumann boundaries.
	File names ending in _08cfl.txt are for a test with
	a slightly higher CFL value, that resulted in an unstable eigenvalue
	range for some grid refinements (h=0.076). Values were calculated
	numerically by attaching an eigenvalue slot to an iterative solver in
	deal.II.
	
dirichlet_boundary_w_cutdg_error_series
dirichlet_boundary_w_cuthermite_error_series
homogeneous_neumann_w_cutdg_error_series
homogeneous_neumann_w_cuthermite_error_series:
	These folders contain .txt files showing the L2 error calculated over
	the entire domain at each time-step, and the minimum and maximum volume
	ratios of cut elements. The first entry is the L2 error
	at the initial time (t=0), and corresponds to the error from projecting
	initial conditions to the basis. The final entry is the error at the
	final time-step, which was the first multiple of dt after time T=3.
	Values were obtained by integrating the difference between an exact
	known solution and the calculated solution function with a Gaussian
	quadrature rule.
	
homogeneous_neumann_varied_geometry_tests:
	This folder contains .vtu files recording the values of solutions over
	elements in the computational domain. File names indicate which domain
	shape, type of element function, and element width h were used. The file
	'levelset_data_for_domain_intrusion.vtu' contains information about the
	levelset, which needed a separate .vtu file to correctly visualise.
	
