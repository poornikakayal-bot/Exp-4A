# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
HPF 
```
clc;
clear;
close;

// FIR HIGH PASS FILTER USING RECTANGULAR WINDOW

// Input
N = evstr(input("Enter number of samples N: ", "string"));
wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// Convert cutoff frequency
Wc = wc_pi * %pi;

// Sample index
n = 0:N-1;

// Alpha
alpha = (N-1)/2;

// Initialize
h = zeros(1,N);

// Ideal High Pass Filter
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        h(k) = 1 - Wc/%pi;
    else
        h(k) = (sin(%pi*x) - sin(Wc*x)) / (%pi*x);
    end

end

// Rectangular Window
w = ones(1,N);

// FIR coefficients
h = h .* w;

// Display
disp("FIR HIGH PASS FILTER COEFFICIENTS:");
disp(h);

// Impulse response
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR High Pass Filter - Rectangular Window");

// Frequency response
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m) * ...
        exp(-%i*omega(k)*n(m));
    end
end

// Magnitude response
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR High Pass Filter - Frequency Response");
```
LPF
```
clc;
clear;
close;

// FIR LOW PASS FILTER USING RECTANGULAR WINDOW

// Input from user
N = evstr(input("Enter number of samples: ", "string"));
wc_value = evstr(input("Enter cutoff frequency in pi: ", "string"));

// Convert cutoff frequency
Wc = wc_value * %pi;

// Sample index
n = 0:N-1;

// Alpha
alpha = (N-1)/2;

// Initialize
hd = zeros(1,N);

// Ideal Low Pass Filter
for k = 1:N
    x = n(k) - alpha;

    if x == 0 then
        hd(k) = Wc/%pi;
    else
        hd(k) = sin(Wc*x)/(%pi*x);
    end
end

// Rectangular Window
w = ones(1,N);

// FIR coefficients
h = hd .* w;

// Display
disp("FIR LOW PASS FILTER COEFFICIENTS:");
disp(h);

// Impulse Response
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("Impulse Response");

// Frequency Response
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// Magnitude
Hmag = abs(H);

// Frequency Response Plot
subplot(2,1,2);
plot(omega,Hmag);
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Low Pass Filter - Frequency Response");
(lowpass)
```
BPF
```
clc;
clear;
close;

// FIR BAND PASS FILTER USING RECTANGULAR WINDOW

// Input
N = evstr(input("Enter number of samples N: ", "string"));
wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));
wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// Convert to radians
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// Sample index
n = 0:N-1;

// Alpha
alpha = (N-1)/2;

// Initialize
h = zeros(1,N);

// Ideal Band Pass Filter
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        h(k) = (Wc2-Wc1)/%pi;
    else
        h(k) = (sin(Wc2*x)-sin(Wc1*x)) / (%pi*x);
    end

end

// Rectangular Window
w = ones(1,N);

// FIR coefficients
h = h .* w;

// Display coefficients
disp("FIR BAND PASS FILTER COEFFICIENTS:");
disp(h);

// Impulse response
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Pass Filter - Rectangular Window");

// Frequency response
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m) * ...
        exp(-%i*omega(k)*n(m));
    end
end

// Magnitude response
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Pass Filter - Frequency Response");
```
BSP
```
clc;
clear;
close;

// FIR BAND STOP FILTER USING RECTANGULAR WINDOW

// Input
N = evstr(input("Enter number of samples N: ", "string"));
wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));
wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// Convert cutoff frequencies to radians
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// Sample index
n = 0:N-1;

// Alpha
alpha = (N-1)/2;

// Initialize
h = zeros(1,N);

// Ideal Band Stop Filter
for k = 1:N
    
    x = n(k) - alpha;
    
    if x == 0 then
        h(k) = 1 - (Wc2-Wc1)/%pi;
    else
        h(k) = (sin(Wc1*x) - sin(Wc2*x)) / (%pi*x);
    end
    
end

// Rectangular Window
w = ones(1,N);

// Final FIR coefficients
h = h .* w;

// Display coefficients
disp("FIR BAND STOP FILTER COEFFICIENTS:");
disp(h);

// Impulse response
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Stop Filter - Rectangular Window");

// Frequency response
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// Magnitude response
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Stop Filter - Frequency Response");
(band stop)
```

# OUTPUT for LPF,HPF,BPF, BSF
LPF
<img width="1532" height="895" alt="Screenshot 2026-12-08 185556" src="https://github.com/user-attachments/assets/94aee3a7-20be-4137-9b3a-6d4539a32a96" />
HPF
<img width="1527" height="902" alt="Screenshot 2026-12-08 185656" src="https://github.com/user-attachments/assets/1e627def-4669-4736-8dc9-03363a70668b" />
BPF
<img width="1537" height="896" alt="Screenshot 2026-12-08 185750" src="https://github.com/user-attachments/assets/73893b04-0e68-4d76-bbe3-95e5dd6e2b1d" />
BSP
<img width="1057" height="610" alt="Screenshot 2026-12-08 185843" src="https://github.com/user-attachments/assets/24e5bdb4-bcb3-473a-aef2-ddad522d7e60" />

# RESULT
Thus, the FIR digital filters using rectangular window is successfully verified
