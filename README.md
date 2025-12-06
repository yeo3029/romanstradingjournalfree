[Index.html](https://github.com/user-attachments/files/23990651/Index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Romans Journal - Professional Trading Journal</title>
  <meta name="description" content="Advanced trading journal for tracking performance, analyzing statistics, and improving trading discipline">
  <style type="text/css">
    p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px Helvetica; -webkit-text-stroke: #000000}
    p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px Helvetica; -webkit-text-stroke: #000000; min-height: 14.0px}
    span.s1 {font-kerning: none}
  </style>
</head>
<body>
<p class="p1"><span class="s1">&lt;!DOCTYPE html&gt;</span></p>
<p class="p1"><span class="s1">&lt;html lang="en"&gt;</span></p>
<p class="p1"><span class="s1">&lt;head&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;meta charset="UTF-8"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;title&gt;Romans Journal - Professional Trading Journal&lt;/title&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;meta name="description" content="Advanced trading journal for tracking performance, analyzing statistics, and improving trading discipline"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;link rel="icon" href="data:image/svg+xml,&lt;svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22&gt;&lt;text y=%22.9em%22 font-size=%2290%22&gt;📈&lt;/text&gt;&lt;/svg&gt;"&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script src="https://cdn.tailwindcss.com"&gt;&lt;/script&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script src="https://cdn.jsdelivr.net/npm/chart.js"&gt;&lt;/script&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"&gt;&lt;/script&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"&gt;&lt;/script&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script src="https://unpkg.com/@babel/standalone/babel.min.js"&gt;&lt;/script&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Simple SHA-256 implementation for password hashing</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>async function sha256(message) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const msgBuffer = new TextEncoder().encode(message);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const hashBuffer = await crypto.subtle.digest('SHA-256', msgBuffer);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const hashArray = Array.from(new Uint8Array(hashBuffer));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const hashHex = hashArray.map(b =&gt; b.toString(16).padStart(2, '0')).join('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>return hashHex;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/script&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;style&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Custom styles for better UI */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>body {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: #000;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>color: #fff;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Custom scrollbar */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>::-webkit-scrollbar {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>width: 8px;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>height: 8px;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>::-webkit-scrollbar-track {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background: #1a1a1a;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>::-webkit-scrollbar-thumb {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background: #7f1d1d;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>border-radius: 4px;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>::-webkit-scrollbar-thumb:hover {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background: #991b1b;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Selection color */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>::selection {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: rgba(127, 29, 29, 0.5);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>color: white;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Smooth transitions */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>* {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>transition: background-color 0.2s, border-color 0.2s, color 0.2s;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Trade log styles */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.trade-log-row:hover {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: rgba(55, 65, 81, 0.5);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Calendar day styles */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.calendar-day {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>min-height: 80px;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>border: 1px solid rgba(55, 65, 81, 0.5);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.calendar-day:hover {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: rgba(55, 65, 81, 0.3);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.calendar-day.positive {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: rgba(34, 197, 94, 0.1);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.calendar-day.negative {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>background-color: rgba(239, 68, 68, 0.1);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Smooth chart animation */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.chart-container {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>position: relative;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>height: 300px;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>width: 100%;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>/* Auth form styles */</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>.auth-form {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>animation: fadeIn 0.3s ease-in-out;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>@keyframes fadeIn {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>from { opacity: 0; transform: translateY(-10px); }</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>to { opacity: 1; transform: translateY(0); }</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/style&gt;</span></p>
<p class="p1"><span class="s1">&lt;/head&gt;</span></p>
<p class="p1"><span class="s1">&lt;body class="min-h-screen bg-black"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;noscript&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;div class="bg-red-900 text-white p-4 text-center"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;p class="text-lg font-bold"&gt;JavaScript is required to run Romans Journal.&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;p class="mt-2"&gt;Please enable JavaScript in your browser to use this trading journal.&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/noscript&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;div id="loading" class="fixed inset-0 bg-black flex flex-col items-center justify-center z-50"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;div class="text-center"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;div class="inline-block animate-spin rounded-full h-16 w-16 border-t-4 border-b-4 border-red-900 mb-4"&gt;&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;h1 class="text-3xl font-bold text-red-900 mb-2"&gt;Romans Journal&lt;/h1&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;p class="text-neutral-400"&gt;Loading trading journal...&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/div&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;div id="root" class="opacity-0"&gt;&lt;/div&gt;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;footer class="bg-neutral-900 border-t border-neutral-800 py-6 mt-12"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;div class="max-w-7xl mx-auto px-6"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;div class="flex flex-col md:flex-row justify-between items-center"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>&lt;div class="mb-4 md:mb-0"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>&lt;h3 class="text-2xl font-bold text-red-900"&gt;Romans Journal&lt;/h3&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>&lt;p class="text-neutral-400 text-sm mt-1"&gt;Professional Trading Journal &amp; Analytics&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>&lt;div class="text-center md:text-right"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>&lt;p class="text-neutral-400 text-sm"&gt;Track. Analyze. Improve.&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>&lt;p class="text-neutral-500 text-xs mt-2"&gt;All data is stored locally in your browser&lt;/p&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>&lt;/div&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/footer&gt;</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;script type="text/babel"&gt;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const { useState, useEffect, useRef } = React;</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Lucide React Icons (inline SVG components)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const PlusCircleIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('circle', { cx: "12", cy: "12", r: "10" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "12", y1: "8", x2: "12", y2: "16" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "8", y1: "12", x2: "16", y2: "12" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const XIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "18", y1: "6", x2: "6", y2: "18" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "6", y1: "6", x2: "18", y2: "18" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const CheckSquareIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "9 11 12 14 22 4" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const TrendingUpIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "23 6 13.5 15.5 8.5 10.5 1 18" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "17 6 23 6 23 12" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const FileTextIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "14 2 14 8 20 8" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "16", y1: "13", x2: "8", y2: "13" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "16", y1: "17", x2: "8", y2: "17" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "10", y1: "9", x2: "8", y2: "9" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const BarChart3Icon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "18", y1: "20", x2: "18", y2: "10" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "12", y1: "20", x2: "12", y2: "4" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "6", y1: "20", x2: "6", y2: "14" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const SettingsIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('circle', { cx: "12", cy: "12", r: "3" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M12 1v6m0 6v6m0-18l-4 2m4-2l4 2m-8 14l4 2m-4-2l-2-4m2 4l2 4m6-6l4-2m-4 2l2-4m-2 4l-2 4" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const LogOutIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "16 17 21 12 16 7" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "21", y1: "12", x2: "9", y2: "12" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const UserIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('circle', { cx: "12", cy: "7", r: "4" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const DownloadIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "7 10 12 15 17 10" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "12", y1: "15", x2: "12", y2: "3" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const UploadIcon = ({ size = 24, className = "" }) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('svg', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>className: className,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>width: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>height: size,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>viewBox: "0 0 24 24",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>fill: "none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>stroke: "currentColor",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>strokeWidth: "2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('path', { d: "M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('polyline', { points: "17 8 12 3 7 8" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>React.createElement('line', { x1: "12", y1: "3", x2: "12", y2: "15" }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Chart Component for Trade Performance</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const TradePerformanceChart = ({ trades, accountId = null }) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const chartRef = useRef(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const chartInstance = useRef(null);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>useEffect(() =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (chartRef.current) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Filter trades if accountId is provided</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const filteredTrades = accountId<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>? trades.filter(t =&gt; t.accountId === accountId)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>: trades;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Sort trades by date</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const sortedTrades = [...filteredTrades].sort((a, b) =&gt;<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>new Date(a.date + ' ' + a.time) - new Date(b.date + ' ' + b.time)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Calculate cumulative P&amp;L</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>let cumulativePnL = 0;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const labels = [];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const data = [];</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>sortedTrades.forEach(trade =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>cumulativePnL += parseFloat(trade.result || 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>labels.push(new Date(trade.date).toLocaleDateString('en-US', { month: 'short', day: 'numeric' }));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>data.push(cumulativePnL);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>});</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Create or update chart</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (chartInstance.current) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>chartInstance.current.destroy();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const ctx = chartRef.current.getContext('2d');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>chartInstance.current = new Chart(ctx, {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>type: 'line',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>data: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>labels: labels,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>datasets: [{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>label: 'Cumulative P&amp;L',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>data: data,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>borderColor: data[data.length - 1] &gt;= data[0] ? '#22c55e' : '#ef4444',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>backgroundColor: data[data.length - 1] &gt;= data[0] ? 'rgba(34, 197, 94, 0.1)' : 'rgba(239, 68, 68, 0.1)',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>fill: true,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>tension: 0.4, // Smooth line</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pointBackgroundColor: data.map((value, index) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const trade = sortedTrades[index];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>return trade.outcome === 'win' ? '#22c55e' : '#ef4444';</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pointRadius: 4,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pointHoverRadius: 6</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}]</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>options: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>responsive: true,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>maintainAspectRatio: false,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>plugins: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>legend: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>display: false</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>tooltip: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>mode: 'index',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>intersect: false,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>callbacks: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>label: function(context) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>const trade = sortedTrades[context.dataIndex];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>return [</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>`Pair: ${trade.pair}`,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>`Result: $${parseFloat(trade.result).toFixed(2)}`,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>`Cumulative: $${context.raw.toFixed(2)}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>scales: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>x: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>grid: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>color: 'rgba(55, 65, 81, 0.3)'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>ticks: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>color: '#9ca3af'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>y: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>grid: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>color: 'rgba(55, 65, 81, 0.3)'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>ticks: {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>color: '#9ca3af',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>callback: function(value) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>return '$' + value;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>});</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (chartInstance.current) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>chartInstance.current.destroy();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}, [trades, accountId]);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>return React.createElement('div', { className: "chart-container" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('canvas', { ref: chartRef })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Calendar Component</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const TradeCalendar = ({ trades, accountId = null, onDayClick }) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [currentDate, setCurrentDate] = useState(new Date());</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Filter trades if accountId is provided</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const filteredTrades = accountId<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>? trades.filter(t =&gt; t.accountId === accountId)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>: trades;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Group trades by date</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const tradesByDate = {};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>filteredTrades.forEach(trade =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const date = trade.date;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (!tradesByDate[date]) tradesByDate[date] = [];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>tradesByDate[date].push(trade);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>});</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Calculate daily totals</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const dailyTotals = {};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>Object.keys(tradesByDate).forEach(date =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const total = tradesByDate[date].reduce((sum, trade) =&gt; sum + parseFloat(trade.result || 0), 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>dailyTotals[date] = {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>total,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>tradeCount: tradesByDate[date].length,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>isPositive: total &gt;= 0</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>});</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Get current month details</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const year = currentDate.getFullYear();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const month = currentDate.getMonth();</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Get first day of month</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const firstDay = new Date(year, month, 1);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Get last day of month</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const lastDay = new Date(year, month + 1, 0);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Calculate days in month</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const daysInMonth = lastDay.getDate();</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Get day of week for first day (0 = Sunday, 1 = Monday, etc.)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const firstDayOfWeek = firstDay.getDay();</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Create calendar grid</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const weeks = [];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>let week = [];</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Add empty cells for days before first day of month</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>for (let i = 0; i &lt; firstDayOfWeek; i++) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>week.push(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Add days of month</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>for (let day = 1; day &lt;= daysInMonth; day++) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const dayData = dailyTotals[dateStr] || null;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>week.push({</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>day,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>date: dateStr,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>data: dayData</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>});</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (week.length === 7) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>weeks.push(week);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>week = [];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Add empty cells for remaining days in last week</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>if (week.length &gt; 0) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>while (week.length &lt; 7) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>week.push(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>weeks.push(week);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Month names</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const monthNames = ["January", "February", "March", "April", "May", "June",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                         </span>"July", "August", "September", "October", "November", "December"];</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const navigateMonth = (direction) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const newDate = new Date(currentDate);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>newDate.setMonth(newDate.getMonth() + direction);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>setCurrentDate(newDate);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>return React.createElement('div', { className: "bg-neutral-900 p-4 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('div', { className: "flex justify-between items-center mb-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>onClick: () =&gt; navigateMonth(-1),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>className: "text-neutral-400 hover:text-white"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}, "←"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('h3', { className: "text-lg font-semibold" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>`${monthNames[month]} ${year}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>onClick: () =&gt; navigateMonth(1),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>className: "text-neutral-400 hover:text-white"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}, "→")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('div', { className: "grid grid-cols-7 gap-1 mb-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'].map(day =&gt;<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { key: day, className: "text-center text-neutral-500 text-sm p-2" }, day)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('div', { className: "grid grid-cols-7 gap-1" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>weeks.flat().map((dayInfo, index) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>if (!dayInfo) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>return React.createElement('div', { key: index, className: "calendar-day p-1" });</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const { day, date, data } = dayInfo;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const hasTrades = data !== null;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>return React.createElement('div', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>key: index,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: `calendar-day p-1 cursor-pointer ${hasTrades ? (data.isPositive ? 'positive' : 'negative') : ''}`,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: () =&gt; hasTrades &amp;&amp; onDayClick(date)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "text-right text-sm mb-1" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('span', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `font-semibold ${hasTrades ? 'text-white' : 'text-neutral-600'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, day)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">              </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>hasTrades &amp;&amp; React.createElement('div', { className: "text-xs space-y-1" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `font-bold ${data.isPositive ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, `$${data.total.toFixed(2)}`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "text-neutral-400" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>`${data.tradeCount} trade${data.tradeCount !== 1 ? 's' : ''}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Trade Log Component</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>const TradeLog = ({ trades, accountId = null, onTradeClick }) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Filter trades if accountId is provided</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const filteredTrades = accountId<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>? trades.filter(t =&gt; t.accountId === accountId)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>: trades;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Sort by date (newest first)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const sortedTrades = [...filteredTrades].sort((a, b) =&gt;<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>new Date(b.date + ' ' + b.time) - new Date(a.date + ' ' + a.time)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">      </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>return React.createElement('div', { className: "bg-neutral-900 rounded-lg border border-neutral-800 overflow-hidden" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('div', { className: "overflow-x-auto" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('table', { className: "w-full" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('thead', { className: "bg-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('tr', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "Date"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "Pair"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "Side"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "RR"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "Status"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "P&amp;L"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('th', { className: "text-left p-4 text-sm font-semibold text-neutral-400" }, "Net P&amp;L")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('tbody', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>sortedTrades.length &gt; 0 ?<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>sortedTrades.map(trade =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const result = parseFloat(trade.result || 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const isWin = trade.outcome === 'win';</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const riskAmount = parseFloat(trade.risk || 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const percentChange = riskAmount &gt; 0 ? (result / riskAmount * 100).toFixed(2) : '0.00';</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Determine side (buy/sell) from bias</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const side = trade.bias === 'Bullish' ? 'BUY' : trade.bias === 'Bearish' ? 'SELL' : 'N/A';</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>return React.createElement('tr', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>key: trade.id,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "trade-log-row border-b border-neutral-800 hover:bg-neutral-800 cursor-pointer",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>onClick: () =&gt; onTradeClick(trade)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "text-sm" },<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>new Date(trade.date).toLocaleDateString('en-US', { month: 'short', day: 'numeric' })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "text-xs text-neutral-500" }, trade.time || '')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4 font-semibold" }, trade.pair),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('span', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: `px-2 py-1 rounded text-xs font-semibold ${side === 'BUY' ? 'bg-green-900 text-green-300' : side === 'SELL' ? 'bg-red-900 text-red-300' : 'bg-neutral-700 text-neutral-300'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}, side)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" }, trade.rr || 'N/A'),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "flex items-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: `w-3 h-3 rounded-full mr-2 ${isWin ? 'bg-green-500' : 'bg-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('span', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: `font-semibold ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>}, isWin ? 'WIN' : 'LOSS')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: `font-semibold ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}, `${percentChange}%`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: `text-sm ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}, `$${result.toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('td', { className: "p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: `font-bold text-lg ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}, `$${result.toFixed(2)}`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: `w-full h-1 mt-1 ${isWin ? 'bg-green-500' : 'bg-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>:</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('tr', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('td', { colSpan: "7", className: "p-8 text-center text-neutral-500" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>"No trades found. Add your first trade!"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>function TradingJournal() {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [currentPage, setCurrentPage] = useState('dashboard');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [showChecklist, setShowChecklist] = useState(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [user, setUser] = useState(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [emailInput, setEmailInput] = useState('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [passwordInput, setPasswordInput] = useState('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [authMode, setAuthMode] = useState('login'); // 'login' or 'register'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [accounts, setAccounts] = useState([]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [trades, setTrades] = useState([]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [selectedAccountId, setSelectedAccountId] = useState(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [selectedTrade, setSelectedTrade] = useState(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [selectedDate, setSelectedDate] = useState(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [newTrade, setNewTrade] = useState({</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>pair: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>date: new Date().toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>risk: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>rr: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>outcome: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>confidence: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>bias: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>confirmation: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>screenshot: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>notes: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>accountId: ''</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>});</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [newAccount, setNewAccount] = useState({ name: '', balance: '' });</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [logAccountFilter, setLogAccountFilter] = useState('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const [showUserMenu, setShowUserMenu] = useState(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const fileInputRef = useRef(null);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const checklist = [</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>'Market structure analyzed',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>'Key levels identified',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>'Risk management set',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>'Trade plan documented',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>'Emotional state checked'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>];</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Simple hash function for passwords</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const hashPassword = async (password) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const encoder = new TextEncoder();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const data = encoder.encode(password);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const hashBuffer = await crypto.subtle.digest('SHA-256', data);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const hashArray = Array.from(new Uint8Array(hashBuffer));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const hashHex = hashArray.map(b =&gt; b.toString(16).padStart(2, '0')).join('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return hashHex;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Initialize with user authentication</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>useEffect(() =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Hide loading screen</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>document.getElementById('loading').style.display = 'none';</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>document.getElementById('root').classList.remove('opacity-0');</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Check if user is already logged in</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const storedUser = localStorage.getItem('tradingJournalUser');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (storedUser) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userData = JSON.parse(storedUser);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setUser(userData);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Load user-specific data</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userAccountsKey = `tradingAccounts_${userData.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userTradesKey = `tradingTrades_${userData.email}`;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const storedAccounts = localStorage.getItem(userAccountsKey);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const storedTrades = localStorage.getItem(userTradesKey);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (storedAccounts) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const parsedAccounts = JSON.parse(storedAccounts);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setAccounts(parsedAccounts);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>if (parsedAccounts.length &gt; 0) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>setSelectedAccountId(parsedAccounts[0].id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>setLogAccountFilter(parsedAccounts[0].id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// Create sample accounts if none exist for this user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const sampleAccounts = [</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: '1', name: 'Main Trading Account', initialBalance: 10000, currentBalance: 11250 },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: '2', name: 'Swing Trading Account', initialBalance: 5000, currentBalance: 5250 },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: '3', name: 'Scalping Account', initialBalance: 3000, currentBalance: 2850 }</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setAccounts(sampleAccounts);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setSelectedAccountId('1');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setLogAccountFilter('1');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>localStorage.setItem(userAccountsKey, JSON.stringify(sampleAccounts));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (storedTrades) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setTrades(JSON.parse(storedTrades));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// Create sample trades if none exist for this user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const today = new Date();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const yesterday = new Date(today);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>yesterday.setDate(yesterday.getDate() - 1);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const twoDaysAgo = new Date(today);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>twoDaysAgo.setDate(twoDaysAgo.getDate() - 2);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const threeDaysAgo = new Date(today);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>threeDaysAgo.setDate(threeDaysAgo.getDate() - 3);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const fourDaysAgo = new Date(today);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>fourDaysAgo.setDate(fourDaysAgo.getDate() - 4);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const sampleTrades = [</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>id: '1',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pair: 'EUR/USD',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>date: today.toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>time: '09:30',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>risk: '100',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>rr: '1:2',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>outcome: 'win',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confidence: 'High',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>bias: 'Bullish',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confirmation: 'Price action + RSI divergence',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>notes: 'Nice breakout from consolidation',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accountId: '1',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>result: '200'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>id: '2',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pair: 'GBP/JPY',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>date: yesterday.toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>time: '14:45',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>risk: '75',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>rr: '1:1.5',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>outcome: 'loss',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confidence: 'Medium',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>bias: 'Bearish',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confirmation: 'Break of key support',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>notes: 'False breakout, got stopped out',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accountId: '1',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>result: '-75'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>id: '3',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pair: 'BTC/USD',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>date: twoDaysAgo.toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>time: '16:20',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>risk: '200',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>rr: '1:3',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>outcome: 'win',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confidence: 'High',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>bias: 'Bullish',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confirmation: 'Order block + market structure shift',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>notes: 'Perfect entry at liquidity grab',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accountId: '2',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>result: '600'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>id: '4',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pair: 'AAPL',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>date: threeDaysAgo.toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>time: '10:15',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>risk: '150',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>rr: '1:1.8',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>outcome: 'win',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confidence: 'Medium',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>bias: 'Bullish',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confirmation: 'Earnings breakout',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>notes: 'Strong earnings report',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accountId: '1',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>result: '270'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>id: '5',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>pair: 'TSLA',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>date: fourDaysAgo.toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>time: '11:30',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>risk: '120',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>rr: '1:1.2',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>outcome: 'loss',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confidence: 'Low',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>bias: 'Bearish',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>confirmation: 'Failed breakout',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>notes: 'Market reversal',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accountId: '3',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>result: '-120'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setTrades(sampleTrades);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>localStorage.setItem(userTradesKey, JSON.stringify(sampleTrades));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}, []);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const handleLogin = async () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (!emailInput || !passwordInput) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert("Please enter both email and password.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>return;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Get stored users</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const storedUsers = JSON.parse(localStorage.getItem('tradingJournalUsers') || '[]');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const hashedPassword = await hashPassword(passwordInput);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (authMode === 'login') {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Login existing user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const user = storedUsers.find(u =&gt; u.email === emailInput &amp;&amp; u.password === hashedPassword);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (user) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const userData = { email: user.email, joined: user.joined };</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setUser(userData);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>localStorage.setItem('tradingJournalUser', JSON.stringify(userData));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// Reset form</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setEmailInput('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setPasswordInput('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>alert("Invalid email or password. Please try again.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Register new user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const existingUser = storedUsers.find(u =&gt; u.email === emailInput);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (existingUser) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>alert("An account with this email already exists. Please login instead.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setAuthMode('login');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>return;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const newUser = {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>email: emailInput,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>password: hashedPassword,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>joined: new Date().toISOString()</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>};</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Save user to users list</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updatedUsers = [...storedUsers, newUser];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem('tradingJournalUsers', JSON.stringify(updatedUsers));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Login the new user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userData = { email: newUser.email, joined: newUser.joined };</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setUser(userData);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem('tradingJournalUser', JSON.stringify(userData));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Reset form</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setEmailInput('');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setPasswordInput('');</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert("Account created successfully! You are now logged in.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const handleLogout = () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (confirm("Are you sure you want to log out?")) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setUser(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setAccounts([]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setTrades([]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setSelectedAccountId(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setSelectedTrade(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setSelectedDate(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.removeItem('tradingJournalUser');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setCurrentPage('dashboard');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const handleExport = () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const data = {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>user,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>accounts,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>trades,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>exportDate: new Date().toISOString(),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>version: '1.0'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const url = URL.createObjectURL(blob);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const a = document.createElement('a');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>a.href = url;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>a.download = `romans-journal-backup-${new Date().toISOString().split('T')[0]}.json`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>document.body.appendChild(a);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>a.click();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>document.body.removeChild(a);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>URL.revokeObjectURL(url);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const handleImport = (event) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const file = event.target.files[0];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (!file) return;</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const reader = new FileReader();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>reader.onload = (e) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>try {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const data = JSON.parse(e.target.result);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// Basic validation</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>if (data.user &amp;&amp; Array.isArray(data.accounts) &amp;&amp; Array.isArray(data.trades)) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>if (confirm("This will overwrite your current session with the imported data. Are you sure?")) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>// Update State</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setUser(data.user);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setAccounts(data.accounts);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setTrades(data.trades);</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>// Update LocalStorage for the imported user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>localStorage.setItem('tradingJournalUser', JSON.stringify(data.user));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const userAccountsKey = `tradingAccounts_${data.user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const userTradesKey = `tradingTrades_${data.user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>localStorage.setItem(userAccountsKey, JSON.stringify(data.accounts));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>localStorage.setItem(userTradesKey, JSON.stringify(data.trades));</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>// Also ensure this user exists in the users list so login works later</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const storedUsers = JSON.parse(localStorage.getItem('tradingJournalUsers') || '[]');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const existingUserIndex = storedUsers.findIndex(u =&gt; u.email === data.user.email);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>if (existingUserIndex === -1) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// If user doesn't exist in local DB (e.g. imported on new device), add them</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Note: Password won't work since we don't have the hash, so user might need to re-register</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// or we just rely on the session for now.</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>alert("Data imported. Note: If this is a new device, you may need to re-register to set a password for future logins.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>alert("Data imported successfully!");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setCurrentPage('dashboard');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>// Force reload to clean up any stale state</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>window.location.reload();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>alert("Invalid backup file format. Missing required data fields.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>} catch (err) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>alert("Error reading file: " + err.message);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>reader.readAsText(file);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Reset input so same file can be selected again if needed</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>event.target.value = null;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const deleteUserAccount = () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (confirm("⚠️ WARNING: This will permanently delete ALL your data including trades, accounts, and user profile. This action cannot be undone. Are you sure?")) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Remove user data</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userAccountsKey = `tradingAccounts_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userTradesKey = `tradingTrades_${user.email}`;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.removeItem(userAccountsKey);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.removeItem(userTradesKey);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Remove user from users list</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const storedUsers = JSON.parse(localStorage.getItem('tradingJournalUsers') || '[]');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updatedUsers = storedUsers.filter(u =&gt; u.email !== user.email);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem('tradingJournalUsers', JSON.stringify(updatedUsers));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Logout user</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>handleLogout();</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert("Your account and all data have been permanently deleted.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const addAccount = () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (newAccount.name &amp;&amp; newAccount.balance) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const account = {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>id: Date.now().toString(),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>name: newAccount.name,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>initialBalance: parseFloat(newAccount.balance),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>currentBalance: parseFloat(newAccount.balance),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>created: new Date().toISOString()</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updated = [...accounts, account];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setAccounts(updated);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Save to user-specific storage</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userAccountsKey = `tradingAccounts_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem(userAccountsKey, JSON.stringify(updated));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setNewAccount({ name: '', balance: '' });</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Set as selected account</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setSelectedAccountId(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setLogAccountFilter(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const deleteAccount = (id) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (accounts.length &lt;= 1) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert("You must have at least one trading account.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>return;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (confirm("Are you sure you want to delete this account? All associated trades will also be deleted.")) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updated = accounts.filter(a =&gt; a.id !== id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updatedTrades = trades.filter(t =&gt; t.accountId !== id);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setAccounts(updated);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setTrades(updatedTrades);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Save to user-specific storage</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userAccountsKey = `tradingAccounts_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userTradesKey = `tradingTrades_${user.email}`;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem(userAccountsKey, JSON.stringify(updated));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem(userTradesKey, JSON.stringify(updatedTrades));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (selectedAccountId === id) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const newSelectedId = updated.length &gt; 0 ? updated[0].id : null;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setSelectedAccountId(newSelectedId);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setLogAccountFilter(newSelectedId);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (selectedTrade &amp;&amp; selectedTrade.accountId === id) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setSelectedTrade(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const addTrade = () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>if (newTrade.pair &amp;&amp; newTrade.date &amp;&amp; newTrade.outcome &amp;&amp; newTrade.accountId &amp;&amp; newTrade.risk &amp;&amp; newTrade.rr) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const riskAmount = parseFloat(newTrade.risk);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const rrParts = newTrade.rr.split(':');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (rrParts.length !== 2) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>alert("Please enter Risk:Reward ratio in format like '1:2'");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>return;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const rrRatio = parseFloat(rrParts[1]) / parseFloat(rrParts[0]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const result = newTrade.outcome === 'win' ? riskAmount * rrRatio : -riskAmount;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const trade = {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>...newTrade,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>id: Date.now().toString(),<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>result: result.toString(),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>timestamp: new Date().toISOString()</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const updated = [...trades, trade];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setTrades(updated);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Save to user-specific storage</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const userTradesKey = `tradingTrades_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>localStorage.setItem(userTradesKey, JSON.stringify(updated));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Update account balance</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>const accountIndex = accounts.findIndex(a =&gt; a.id === newTrade.accountId);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>if (accountIndex !== -1) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const updatedAccounts = [...accounts];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>updatedAccounts[accountIndex].currentBalance += result;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setAccounts(updatedAccounts);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// Save updated accounts</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>const userAccountsKey = `tradingAccounts_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>localStorage.setItem(userAccountsKey, JSON.stringify(updatedAccounts));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Reset form</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>setNewTrade({</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>pair: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>date: new Date().toISOString().split('T')[0],</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>risk: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>rr: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>outcome: '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>confidence: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>bias: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>confirmation: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>screenshot: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>notes: '',<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>accountId: newTrade.accountId || ''</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>});</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Show success message</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert(`Trade added successfully! Result: $${result.toFixed(2)}`);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>} else {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>alert("Please fill in all required fields: Pair, Date, Risk, RR, Outcome, and Account.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const calculateStats = (accountId = null) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const filteredTrades = accountId ? trades.filter(t =&gt; t.accountId === accountId) : trades;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const wins = filteredTrades.filter(t =&gt; parseFloat(t.result) &gt; 0).length;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const losses = filteredTrades.filter(t =&gt; parseFloat(t.result) &lt; 0).length;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const winRate = filteredTrades.length &gt; 0 ? ((wins / filteredTrades.length) * 100).toFixed(1) : 0;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const totalPnL = filteredTrades.reduce((sum, t) =&gt; sum + parseFloat(t.result || 0), 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const avgWin = wins &gt; 0 ? filteredTrades.filter(t =&gt; parseFloat(t.result) &gt; 0).reduce((sum, t) =&gt; sum + parseFloat(t.result), 0) / wins : 0;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const avgLoss = losses &gt; 0 ? filteredTrades.filter(t =&gt; parseFloat(t.result) &lt; 0).reduce((sum, t) =&gt; sum + parseFloat(t.result), 0) / losses : 0;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const profitFactor = losses &gt; 0 ? Math.abs((avgWin * wins) / (avgLoss * losses)) : wins &gt; 0 ? Infinity : 0;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>wins,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>losses,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>winRate,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>totalPnL,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>total: filteredTrades.length,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>avgWin: avgWin.toFixed(2),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>avgLoss: avgLoss.toFixed(2),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>profitFactor: profitFactor.toFixed(2)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>};</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const getRecentTrades = (limit = 5) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return [...trades]</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>.sort((a, b) =&gt; new Date(b.date + ' ' + b.time) - new Date(a.date + ' ' + a.time))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>.slice(0, limit);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const stats = calculateStats();</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>const TradeReportModal = ({ trade, onClose, date = null }) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>const tradesToShow = trade ? [trade] : (date ? trades.filter(t =&gt; t.date === date) : []);</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return React.createElement('div', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>className: "fixed inset-0 bg-black bg-opacity-75 flex items-center justify-center z-50 p-4",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>onClick: onClose</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>className: "bg-neutral-900 rounded-lg max-w-4xl w-full max-h-[90vh] overflow-y-auto border border-red-900",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>onClick: (e) =&gt; e.stopPropagation()</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "sticky top-0 bg-neutral-900 border-b border-neutral-800 p-6 flex justify-between items-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900" }, "Trade Report Details"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: onClose,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: "text-neutral-400 hover:text-white"<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}, React.createElement(XIcon, { size: 24 }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "p-6 space-y-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>tradesToShow.map(t =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const account = accounts.find(a =&gt; a.id === t.accountId);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>const dailyPercent = account ? ((parseFloat(t.result) / account.initialBalance) * 100).toFixed(2) : 0;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>return React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>key: t.id,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "bg-neutral-800 rounded-lg p-6 border border-neutral-700"<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-2 gap-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h3', { className: "text-red-900 font-semibold mb-4 text-lg" }, "Trade Information"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "space-y-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Trading Pair"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white font-semibold text-lg" }, t.pair)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Date &amp; Time"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" },<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>`${new Date(t.date).toLocaleDateString('en-US', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })} at ${t.time || 'N/A'}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Account"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, account?.name || 'Unknown')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Outcome"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>className: `font-bold text-lg ${t.outcome === 'win' ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>}, t.outcome?.toUpperCase())</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h3', { className: "text-red-900 font-semibold mb-4 text-lg" }, "Performance"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "space-y-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Risk Amount"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white font-semibold" }, `$${parseFloat(t.risk).toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Risk Reward"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, t.rr || 'N/A')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Result"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>className: `font-bold text-2xl ${parseFloat(t.result) &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>}, `$${parseFloat(t.result).toFixed(2)}`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>className: `text-sm ${parseFloat(dailyPercent) &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>}, `${dailyPercent &gt;= 0 ? '+' : ''}${dailyPercent}%`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h3', { className: "text-red-900 font-semibold mb-4 text-lg" }, "Analysis"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "space-y-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Bias"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, t.bias || 'N/A')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Confidence"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, t.confidence || 'N/A')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Confirmation"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, t.confirmation || 'N/A')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h3', { className: "text-red-900 font-semibold mb-4 text-lg" }, "Additional Details"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "space-y-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Notes"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, t.notes || 'No notes added')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>t.screenshot &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm mb-2" }, "Screenshot"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('a', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>href: t.screenshot,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>target: "_blank",<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>rel: "noopener noreferrer",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>className: "text-red-900 hover:text-red-700 underline break-all"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>}, "View Screenshot")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>};</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Auth Screen</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>if (!user) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>return React.createElement('div', { className: "min-h-screen bg-black flex items-center justify-center p-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "bg-neutral-900 p-8 rounded-lg shadow-2xl max-w-md w-full border border-neutral-800 auth-form" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h1', { className: "text-4xl font-bold text-red-900 mb-2 text-center" }, "Romans Journal"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('p', { className: "text-neutral-400 text-center mb-6" }, "Professional Trading Journal &amp; Analytics"),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "flex mb-4 border-b border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onClick: () =&gt; setAuthMode('login'),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `flex-1 py-3 font-semibold ${authMode === 'login' ? 'text-red-900 border-b-2 border-red-900' : 'text-neutral-400'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, "Login"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onClick: () =&gt; setAuthMode('register'),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `flex-1 py-3 font-semibold ${authMode === 'register' ? 'text-red-900 border-b-2 border-red-900' : 'text-neutral-400'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, "Register")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">              </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "space-y-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>type: "email",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>placeholder: "Email Address",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: emailInput,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setEmailInput(e.target.value),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>type: "password",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>placeholder: "Password",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: passwordInput,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setPasswordInput(e.target.value),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>authMode === 'register' &amp;&amp; React.createElement('div', { className: "text-xs text-neutral-500" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>"Password must be at least 6 characters. Your data will be securely stored locally."</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: handleLogin,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: "w-full bg-red-900 text-white py-3 rounded hover:bg-red-800 transition font-semibold mb-4"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}, authMode === 'login' ? "Login to Journal" : "Create Account"),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "text-center text-neutral-500 text-sm" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('p', null, "Your data is stored locally in your browser"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('p', { className: "mt-2" }, "Secure • Private • No server communication")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "mt-6 pt-6 border-t border-neutral-800 text-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Demo login</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setEmailInput('demo@example.com');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setPasswordInput('demo123');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setTimeout(() =&gt; handleLogin(), 100);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: "text-red-900 hover:text-red-700 text-sm"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>}, "Try Demo Account")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>}</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>// Main Application</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>return React.createElement('div', { className: "min-h-screen bg-black text-white" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Hidden File Input for Import</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>type: "file",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>ref: fileInputRef,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>onChange: handleImport,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>className: "hidden",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>accept: ".json"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Trade Report Modal</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>(selectedTrade || selectedDate) &amp;&amp; React.createElement(TradeReportModal, {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>trade: selectedTrade,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>date: selectedDate,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>onClose: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setSelectedTrade(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>setSelectedDate(null);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>}),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// User Menu Dropdown</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>showUserMenu &amp;&amp; React.createElement('div', { className: "fixed right-4 top-20 bg-neutral-900 p-4 rounded-lg shadow-2xl border border-neutral-800 z-50 w-64" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "flex items-center gap-3 mb-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "w-10 h-10 rounded-full bg-red-900 flex items-center justify-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement(UserIcon, { size: 20, className: "text-white" })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('p', { className: "font-semibold" }, user.email),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('p', { className: "text-xs text-neutral-400" }, `Joined ${new Date(user.joined).toLocaleDateString()}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">          </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "space-y-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setShowChecklist(true);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: "w-full text-left px-3 py-2 rounded hover:bg-neutral-800 flex items-center gap-2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement(CheckSquareIcon, { size: 16 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>"Trading Checklist"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>// New Export/Import Buttons</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "border-t border-b border-neutral-800 py-2 my-2 space-y-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: handleExport,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: "w-full text-left px-3 py-2 rounded hover:bg-neutral-800 flex items-center gap-2 text-green-500"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(DownloadIcon, { size: 16 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>"Export Data"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: () =&gt; fileInputRef.current.click(),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: "w-full text-left px-3 py-2 rounded hover:bg-neutral-800 flex items-center gap-2 text-blue-500"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(UploadIcon, { size: 16 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>"Import Data"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>if (confirm("This will reset all your data to default sample data. Continue?")) {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Reset to sample data</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const userAccountsKey = `tradingAccounts_${user.email}`;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const userTradesKey = `tradingTrades_${user.email}`;</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Create sample accounts</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const sampleAccounts = [</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>{ id: '1', name: 'Main Trading Account', initialBalance: 10000, currentBalance: 10000 },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>{ id: '2', name: 'Swing Trading Account', initialBalance: 5000, currentBalance: 5000 },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>{ id: '3', name: 'Scalping Account', initialBalance: 3000, currentBalance: 3000 }</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>];</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setAccounts(sampleAccounts);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>localStorage.setItem(userAccountsKey, JSON.stringify(sampleAccounts));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Clear trades</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setTrades([]);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>localStorage.setItem(userTradesKey, JSON.stringify([]));</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setSelectedAccountId('1');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setLogAccountFilter('1');</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>alert("All data has been reset to default.");</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: "w-full text-left px-3 py-2 rounded hover:bg-neutral-800 flex items-center gap-2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('svg', { width: "16", height: "16", viewBox: "0 0 24 24", fill: "none", stroke: "currentColor", strokeWidth: "2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('path', { d: "M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('path', { d: "M3 3v5h5" })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>"Reset to Default"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: deleteUserAccount,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: "w-full text-left px-3 py-2 rounded hover:bg-red-900 hover:text-white flex items-center gap-2 text-red-500"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement(XIcon, { size: 16 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>"Delete Account &amp; All Data"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "border-t border-neutral-800 pt-2 mt-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: handleLogout,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: "w-full text-left px-3 py-2 rounded hover:bg-neutral-800 flex items-center gap-2"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(LogOutIcon, { size: 16 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>"Logout"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">        </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Header</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('header', { className: "bg-neutral-900 border-b border-neutral-800 p-4 sticky top-0 z-40" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h1', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>className: "text-3xl font-bold text-red-900 cursor-pointer hover:text-red-800 transition text-center sm:text-left",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onClick: () =&gt; setCurrentPage('dashboard')</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>}, "Romans Journal"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "flex gap-4 items-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: () =&gt; setShowChecklist(!showChecklist),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: `flex items-center gap-2 px-4 py-2 rounded transition ${showChecklist ? 'bg-red-900 text-white' : 'text-neutral-400 hover:text-white hover:bg-neutral-800'}`,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>title: "Trading Checklist"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(CheckSquareIcon, { size: 18 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('span', { className: "font-medium text-sm hidden sm:inline" }, "Checklist")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "relative" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onClick: () =&gt; setShowUserMenu(!showUserMenu),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "flex items-center gap-2 px-4 py-2 rounded text-neutral-400 hover:text-white hover:bg-neutral-800"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement(UserIcon, { size: 18 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('span', { className: "font-medium text-sm hidden md:inline" }, user.email.split('@')[0]),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('svg', { width: "16", height: "16", viewBox: "0 0 24 24", fill: "none", stroke: "currentColor", strokeWidth: "2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('polyline', { points: "6 9 12 15 18 9" })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Checklist Sidebar</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>showChecklist &amp;&amp; React.createElement('div', { className: "fixed right-4 top-20 bg-neutral-900 p-4 rounded-lg shadow-2xl border border-neutral-800 z-50 w-72" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "flex justify-between items-center mb-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h3', { className: "text-red-900 font-semibold" }, "Trading Checklist"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('button', { onClick: () =&gt; setShowChecklist(false) },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement(XIcon, { size: 18, className: "text-neutral-400 hover:text-white" })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>checklist.map((item, idx) =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { key: idx, className: "flex items-center gap-2 mb-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('input', { type: "checkbox", className: "w-4 h-4 accent-red-900" }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('label', { className: "text-sm text-neutral-300" }, item)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "mt-4 pt-3 border-t border-neutral-800 text-xs text-neutral-500" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>"Complete before each trading session"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Navigation</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('nav', { className: "bg-neutral-900 border-b border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>React.createElement('div', { className: "max-w-7xl mx-auto px-4 py-3 flex gap-2 sm:gap-6 overflow-x-auto" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>[</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: 'dashboard', icon: TrendingUpIcon, label: 'Dashboard' },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: 'accounts', icon: SettingsIcon, label: 'Accounts' },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: 'statistics', icon: BarChart3Icon, label: 'Statistics' },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: 'tradesLog', icon: FileTextIcon, label: 'Trades Log' },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>{ id: 'addTrade', icon: PlusCircleIcon, label: 'Add Trade' }</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>].map(nav =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>key: nav.id,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setCurrentPage(nav.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>setShowUserMenu(false);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>className: `flex items-center gap-2 px-3 sm:px-4 py-2 rounded transition whitespace-nowrap ${</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>currentPage === nav.id</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>? 'bg-red-900 text-white'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>: 'text-neutral-400 hover:text-white hover:bg-neutral-800'</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(nav.icon, { size: 18 }),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('span', { className: "font-medium text-sm sm:text-base" }, nav.label)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>// Main Content</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>React.createElement('main', { className: "max-w-7xl mx-auto p-4 sm:p-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Dashboard Page</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>currentPage === 'dashboard' &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900 mb-6" }, "Dashboard"),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6 mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2" }, "Total Trades"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-3xl font-bold" }, stats.total)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2" }, "Win Rate"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-3xl font-bold text-green-500" }, `${stats.winRate}%`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2" }, "Total P&amp;L"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `text-3xl font-bold ${stats.totalPnL &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, `$${stats.totalPnL.toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Trade Performance Chart"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "bg-neutral-900 p-4 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement(TradePerformanceChart, { trades: trades })</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">              </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Top Performing Accounts"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "grid grid-cols-1 gap-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accounts.sort((a, b) =&gt; b.currentBalance - a.currentBalance).slice(0, 3).map(account =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>const accountStats = calculateStats(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>const profitPercent = ((account.currentBalance - account.initialBalance) / account.initialBalance * 100).toFixed(2);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>return React.createElement('div', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>key: account.id,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>className: "bg-neutral-900 p-4 rounded-lg border border-neutral-800 cursor-pointer hover:border-red-900 transition",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>setSelectedAccountId(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>setCurrentPage('statistics');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h4', { className: "font-semibold text-lg mb-2" }, account.name),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "flex justify-between" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Balance"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "font-semibold" }, `$${account.currentBalance.toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', { className: "text-right" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Profit/Loss"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>className: `font-semibold ${parseFloat(profitPercent) &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>}, `${profitPercent &gt;= 0 ? '+' : ''}${profitPercent}%`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('p', { className: "text-neutral-400 text-sm mt-2" },<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>`Win Rate: ${accountStats.winRate}% • Trades: ${accountStats.total}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Accounts Page</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>currentPage === 'accounts' &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900 mb-6" }, "Trading Accounts"),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800 mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h3', { className: "text-lg font-semibold mb-4" }, "Add New Account"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "flex flex-col sm:flex-row gap-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>type: "text",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>placeholder: "Account Name (e.g., 'Main Trading')",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: newAccount.name,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setNewAccount({...newAccount, name: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "flex-1 p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>type: "number",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>placeholder: "Initial Balance",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: newAccount.balance,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setNewAccount({...newAccount, balance: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "flex-1 p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onClick: addAccount,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "bg-red-900 text-white px-6 py-3 rounded hover:bg-red-800 transition font-semibold"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, "Add Account")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>accounts.length === 0 ?<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "text-center p-8 bg-neutral-900 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-neutral-500 mb-4" }, "No trading accounts yet."),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Add your first account to start tracking trades.")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>:</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-2 gap-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>accounts.map(account =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const accountStats = calculateStats(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const profitLoss = account.currentBalance - account.initialBalance;</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>const profitPercent = ((profitLoss) / account.initialBalance * 100).toFixed(2);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>return React.createElement('div', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>key: account.id,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800 hover:border-red-900 transition cursor-pointer",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>onClick: () =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>setSelectedAccountId(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>setCurrentPage('statistics');</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', { className: "flex justify-between items-start mb-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('h3', { className: "text-xl font-bold" }, account.name),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>accounts.length &gt; 1 &amp;&amp; React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onClick: (e) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>e.stopPropagation();</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>deleteAccount(account.id);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "text-red-500 hover:text-red-400",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>title: "Delete Account"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}, React.createElement(XIcon, { size: 20 }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', { className: "space-y-3" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "flex justify-between" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Initial Balance"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-white" }, `$${account.initialBalance.toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', { className: "text-right" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-neutral-400 text-sm" }, "Current Balance"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('p', { className: "text-lg font-semibold" }, `$${account.currentBalance.toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "pt-3 border-t border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: `font-semibold text-lg ${parseFloat(profitPercent) &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>}, `${profitPercent &gt;= 0 ? '+' : ''}${profitPercent}% ($${profitLoss.toFixed(2)})`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('div', { className: "grid grid-cols-2 gap-2 mt-2" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>React.createElement('p', { className: "text-sm text-neutral-400" }, "Trades"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>React.createElement('p', { className: "text-white" }, accountStats.total)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>React.createElement('p', { className: "text-sm text-neutral-400" }, "Win Rate"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                            </span>React.createElement('p', { className: "text-white" }, `${accountStats.winRate}%`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Statistics Page</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>currentPage === 'statistics' &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900" }, "Statistics"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "flex gap-3 items-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: selectedAccountId || '',</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setSelectedAccountId(e.target.value || null),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "bg-neutral-800 text-white px-4 py-2 rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('option', { value: "" }, "All Accounts"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accounts.map(acc =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('option', { key: acc.id, value: acc.id }, acc.name)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>selectedAccountId &amp;&amp; React.createElement('div', { className: "bg-neutral-900 p-4 rounded-lg border border-red-900 mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h3', { className: "text-lg font-semibold text-red-900" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>`Viewing: ${accounts.find(a =&gt; a.id === selectedAccountId)?.name}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-2 md:grid-cols-4 gap-4 mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2 text-sm" }, "Total Trades"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-2xl sm:text-3xl font-bold" }, selectedAccountId ? calculateStats(selectedAccountId).total : stats.total)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2 text-sm" }, "Wins"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-2xl sm:text-3xl font-bold text-green-500" }, selectedAccountId ? calculateStats(selectedAccountId).wins : stats.wins)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2 text-sm" }, "Losses"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-2xl sm:text-3xl font-bold text-red-500" }, selectedAccountId ? calculateStats(selectedAccountId).losses : stats.losses)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-2 text-sm" }, "Win Rate"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-2xl sm:text-3xl font-bold text-green-500" }, `${selectedAccountId ? calculateStats(selectedAccountId).winRate : stats.winRate}%`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Trade Performance Chart"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-4 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(TradePerformanceChart, {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>trades: trades,<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accountId: selectedAccountId<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-3 gap-6 mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-4 text-lg" }, "Total P&amp;L"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: `text-4xl font-bold ${(selectedAccountId ? calculateStats(selectedAccountId).totalPnL : stats.totalPnL) &gt;= 0 ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>}, `$${(selectedAccountId ? calculateStats(selectedAccountId).totalPnL : stats.totalPnL).toFixed(2)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-4 text-lg" }, "Average Win"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-4xl font-bold text-green-500" }, `$${selectedAccountId ? calculateStats(selectedAccountId).avgWin : stats.avgWin}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-neutral-400 mb-4 text-lg" }, "Average Loss"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('p', { className: "text-4xl font-bold text-red-500" }, `$${Math.abs(selectedAccountId ? calculateStats(selectedAccountId).avgLoss : stats.avgLoss)}`)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Performance Metrics"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-2 gap-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('h4', { className: "text-neutral-400 mb-2" }, "Profit Factor"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('p', { className: "text-3xl font-bold" }, selectedAccountId ? calculateStats(selectedAccountId).profitFactor : stats.profitFactor)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('h4', { className: "text-neutral-400 mb-2" }, "Expectancy"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('p', { className: "text-3xl font-bold" },<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>`$${((selectedAccountId ? calculateStats(selectedAccountId).totalPnL : stats.totalPnL) / (selectedAccountId ? calculateStats(selectedAccountId).total : stats.total) || 0).toFixed(2)}`</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">              </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "bg-neutral-900 p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Recent Trades Log"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "space-y-3 max-h-64 overflow-y-auto" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>getRecentTrades(5).map(trade =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>const result = parseFloat(trade.result || 0);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>const isWin = trade.outcome === 'win';</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>return React.createElement('div', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>key: trade.id,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>className: "flex justify-between items-center p-3 border-b border-neutral-800 last:border-b-0 hover:bg-neutral-800 cursor-pointer",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>onClick: () =&gt; setSelectedTrade(trade)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('p', { className: "font-semibold" }, trade.pair),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('p', { className: "text-sm text-neutral-400" },<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>new Date(trade.date).toLocaleDateString('en-US', { month: 'short', day: 'numeric' }))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', { className: "text-right" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: `font-bold ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>}, `$${result.toFixed(2)}`),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('p', {<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: `text-sm ${isWin ? 'text-green-500' : 'text-red-500'}`<span class="Apple-converted-space"> </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>}, trade.outcome.toUpperCase())</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "grid grid-cols-1 lg:grid-cols-2 gap-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Monthly Calendar"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(TradeCalendar, {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>trades: trades,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accountId: selectedAccountId,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onDayClick: (date) =&gt; {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>setSelectedDate(date);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>}</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">              </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('h3', { className: "text-xl font-semibold text-red-900 mb-4" }, "Trades Log"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement(TradeLog, {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>trades: trades,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accountId: selectedAccountId,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onTradeClick: (trade) =&gt; setSelectedTrade(trade)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Trades Log Page</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>currentPage === 'tradesLog' &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900" }, "Trades Log"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('div', { className: "flex gap-3 items-center" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>value: logAccountFilter,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>onChange: (e) =&gt; setLogAccountFilter(e.target.value),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>className: "bg-neutral-800 text-white px-4 py-2 rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('option', { value: "" }, "All Accounts"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>accounts.map(acc =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('option', { key: acc.id, value: acc.id }, acc.name)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement(TradeLog, {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>trades: trades,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>accountId: logAccountFilter || null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>onTradeClick: (trade) =&gt; setSelectedTrade(trade)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>),</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>// Add Trade Page</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>currentPage === 'addTrade' &amp;&amp; React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('h2', { className: "text-2xl font-bold text-red-900 mb-6" }, "Add New Trade"),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">            </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>React.createElement('div', { className: "bg-neutral-900 p-4 sm:p-6 rounded-lg border border-neutral-800" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>React.createElement('form', { onSubmit: (e) =&gt; { e.preventDefault(); addTrade(); } },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "grid grid-cols-1 md:grid-cols-2 gap-6 mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Left Column</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('div', { className: "space-y-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Trading Pair *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>type: "text",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>placeholder: "e.g., EUR/USD, BTC/USD, AAPL",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.pair,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, pair: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', { className: "grid grid-cols-2 gap-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Date *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>type: "date",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>value: newTrade.date,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>onChange: (e) =&gt; setNewTrade({...newTrade, date: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Time"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>type: "time",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>value: newTrade.time,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>onChange: (e) =&gt; setNewTrade({...newTrade, time: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Account *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.accountId,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, accountId: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "" }, "Select Account"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>accounts.map(acc =&gt; (</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                          </span>React.createElement('option', { key: acc.id, value: acc.id }, acc.name)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>))</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Risk Amount ($) *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>type: "number",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>step: "0.01",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>placeholder: "e.g., 100",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.risk,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, risk: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                  </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>// Right Column</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('div', { className: "space-y-4" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Risk:Reward Ratio *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>type: "text",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>placeholder: "e.g., 1:2, 1:1.5, 1:3",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.rr,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, rr: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('p', { className: "text-xs text-neutral-500 mt-1" }, "Format: Risk:Reward (e.g., 1:2 means risking 1 to gain 2)")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Outcome *"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.outcome,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, outcome: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>required: true</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "" }, "Select Outcome"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "win" }, "Win"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "loss" }, "Loss"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "breakeven" }, "Breakeven")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Bias / Side"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.bias,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, bias: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "" }, "Select Bias"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "Bullish" }, "Bullish (BUY)"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "Bearish" }, "Bearish (SELL)"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "Neutral" }, "Neutral")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                    </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>React.createElement('div', null,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Confidence Level"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>React.createElement('select', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>value: newTrade.confidence,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>onChange: (e) =&gt; setNewTrade({...newTrade, confidence: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>},</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "" }, "Select Confidence"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "High" }, "High"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "Medium" }, "Medium"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                        </span>React.createElement('option', { value: "Low" }, "Low")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                      </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Confirmation / Setup"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>type: "text",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>placeholder: "e.g., Breakout, Retest, Divergence, etc.",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>value: newTrade.confirmation,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>onChange: (e) =&gt; setNewTrade({...newTrade, confirmation: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Notes / Review"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('textarea', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>placeholder: "Enter trade notes, lessons learned, emotional state, etc.",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>value: newTrade.notes,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>onChange: (e) =&gt; setNewTrade({...newTrade, notes: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>rows: "4",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "mb-6" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('label', { className: "block text-neutral-400 mb-2" }, "Screenshot URL (Optional)"),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('input', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>type: "url",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>placeholder: "Paste screenshot URL (e.g., from Imgur, Cloudinary)",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>value: newTrade.screenshot,</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>onChange: (e) =&gt; setNewTrade({...newTrade, screenshot: e.target.value}),</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "w-full p-3 bg-neutral-800 text-white rounded border border-neutral-700 focus:border-red-900 focus:outline-none"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>})</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>),</span></p>
<p class="p2"><span class="s1"><span class="Apple-converted-space">                </span></span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>React.createElement('div', { className: "flex justify-end" },</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>React.createElement('button', {</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>type: "submit",</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                    </span>className: "bg-red-900 text-white px-8 py-3 rounded hover:bg-red-800 transition font-semibold text-lg"</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                  </span>}, "Add Trade")</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">                </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">              </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">            </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">          </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">        </span>)</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">      </span>);</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>}</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>// Render the app</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">    </span>ReactDOM.render(React.createElement(TradingJournal), document.getElementById('root'));</span></p>
<p class="p1"><span class="s1"><span class="Apple-converted-space">  </span>&lt;/script&gt;</span></p>
<p class="p1"><span class="s1">&lt;/body&gt;</span></p>
<p class="p1"><span class="s1">&lt;/html&gt;</span></p>
</body>
</html>
