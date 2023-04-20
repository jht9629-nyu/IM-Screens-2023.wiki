For my final, I would like to rework this code that I found on open processing to create the same grain effect over images or video. For the final output, I'd like to have it running on one of the monitors on the floor and create physical prints of the results if possible. I really enjoy the thin grainy almost sand-like effect that grows over time. If for some reason, I can't figure out how to map these points to an existing image, I'd like to play around with how I can make this sketch audio reactive - using ffts to alter the shape in surprising ways. 

The geometry reminds me of this:
[Noise Patterns](<iframe width="560" height="315" src="https://www.youtube.com/embed/1KEjtcsZ4TI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>)

[https://editor.p5js.org/oy312/sketches/dnMqXDM5j](https://editor.p5js.org/oy312/sketches/dnMqXDM5j)

[https://openprocessing.org/sketch/1683565](https://openprocessing.org/sketch/1683565)

In order to alter the code so that it may reflect an image rather than the polygons they created - I feel like I need to understand what's going on in the original code. The first sections of the code I understand, but I don't really know what's going on in the following functions that are called in the code. 

function choose_new_pont(ta,tb, a, b) {
	let mult_d = 0.0005
	let td = d(ta,tb, a, b)
	let r =  randomGaussian(td/2, td*mult_d);
	
	let new_p_x = r*(ta - a)/td
	let new_p_y = r*(tb - b)/td
	
	return [new_p_x, new_p_y]
}

function choose_new_pont2(ta,tb, a, b) {

	let td = d(ta,tb, a, b)
	let r = td/2 + tan(td*mult_d)*td*mult_d_2
	
	let new_p_x = -r*(ta - a)/td
	let new_p_y = -r*(tb - b)/td
	
	return [new_p_x, new_p_y]
}

function polygonArr(radius, npoints, angZero) {
  let arr = []
  let angle = TWO_PI / npoints;
  for (let a = angZero; a < TWO_PI + angZero + 0.00001; a += angle) {
    arr.push([cos(a) * radius, sin(a) * radius])
  }
  return arr
}


function changeBG() {
  background("#FFEDDA");
  //background(val);
}