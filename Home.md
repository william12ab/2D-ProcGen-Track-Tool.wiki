Welcome to the SFML_RuleBasedSystem wiki!


next steps
1. finish off tidying up Catmulrom Class
1.1 Make centripetal default.
2. Make finding of control points part of alto - outwith testing, and clean up phase 2
3. tidy up UI
 - generate options for Voronoi, height map, curving, scaling, saving 
 - Buttons for making track and images etc
 - stream line process
4. look at making terrain more complex. the ranges of FBM. look at that app you used and see their best terrain
4.1 look at better ranges for points, maybe more shapes, square, hexagon etc,
4.2 look at finding “best@ values for displacement distribution
4.3 rework displacement distribution
4.4 cap the amount of displacement. so if the displacement amount is <=10 for example keep displacing but soon as not stop.
5. after all of this: plan out layout for 3D app and plan 3D app.
 example:
 - UI
 - flow of app and creation.


number of sites has to be a square number, e.g: 25, sqrt(25) = 5
code to try:

x_spacing = x_grid_size/num_of_sites;
x_modifier = x_spacing/2;
y_spacing = y_grid_size/num_of_sites;
y_modifier = y_spacing/2;

for (number_of_sites) - i
{
for(sqrt(number_of_sites) - j 
{
sites[i] = (x_spacing - x_modifier, y_spacing - y_modifier); 
x_spacing+= x_spacing;
}
y_spacing+= y_spacing;
x_spacing= x_grid_size/num_of_sites;
}