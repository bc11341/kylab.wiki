Major programming exercise:
File: [Chromosome_wide_statistic.txt] records specific statistic values for all "variable sites" on a chromosome; three columns: ID for the site, Position for the site, Value of the statistic. The statistic in this file is iHS.

Write two python scripts for:
1. To extract only sites that are in the region from 61450000 to 61750000; Don't export ID, only export the position and the statistic. Output these results into a new file;
2. To plot a scatter plot for the target region
***
There are two ways to write the script for the first problem (extracting genome for specific regions)
 
First script:

    inp = open ("Chromosome_wide_statistic.txt",'r')
    out = open ("my.target.region.txt",'w')
    for line in inp:
	columns = line.split()
	pos     = int(columns[1])
	if pos < 61450000:
		continue
	elif pos > 61750000:
		print("out of boundary")
		break
	else:
		new_line= columns[1] + "\t" + columns[2] + "\n"
		out.write(new_line)
    inp.close()
    out.close()

Second script:

    inp = open ("Chromosome_wide_statistic.txt",'r')
    out = open ("my.target.region.txt",'w')
    for line in inp:
	columns = line.split()
	pos     = int(columns[1])
	if(pos > 61450000 and pos < 61750000):
		new_line= columns[1] + "\t" + columns[2] + "\n"
		out.write(new_line)
    inp.close()
    out.close()

***
To make a scatterplot, I wrote a script utilizing matplotlib. I also chose to incorporate saving the files automatically instead of manually for future purposes.

    import matplotlib.pyplot as plt
    import numpy as np
    x, y = np.loadtxt('target.region_v3.txt',delimiter="\t", unpack=True)
    plt.scatter(
        x,
        y,
        label="scatterplot",
        color='b', 
        )
    plt.xlabel('Chromosome Position (Mb)')
    plt.ylabel('iHS')
    plt.title('iHS of target genome region')
    plt.savefig('target.region_scatterplot.pdf')
    plt.show()
   