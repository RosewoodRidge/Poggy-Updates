// The map in the cab: the small one over the dashboard and the whole line on a key. Drawn from what server/sv_map.lua
// sends; app.js passes everything on.
// The country's roads, faint under the rails: main roads only, 10 metres a unit (the same as Poggy Stagecoach's map)
var ROADS = 'M-617 377L-621 383L-628 381M-617 377L-617 376M-617 377L-615 376M-615 376L-617 376M-615 376L-609 374M-609 374L-598 355M-598 355L-597 353M-597 353L-581 342M-581 342L-567 345L-559 335M-559 335L-555 327M-559 335L-551 334M-551 334L-538 348M-551 334L-555 327M-555 327L-554 326M-555 327L-569 319M-569 319L-571 318M-569 319L-570 317M-570 317L-571 318M-570 317L-569 296M-569 296L-570 294M-569 296L-570 296M-570 294L-569 285L-576 279L-579 271M-579 271L-580 265M-580 265L-573 254L-554 245M-554 245L-553 246M-554 245L-552 244M-552 244L-553 246M-552 244L-539 235L-530 232L-529 237M-529 237L-525 241L-508 243L-508 262M-533 261L-542 264L-549 272M-533 261L-524 262M-524 262L-518 266M-518 266L-507 270M-508 262L-507 270M-507 270L-506 273M-507 270L-482 272M-482 272L-462 284M-355 260L-354 260M-355 260L-364 260M-364 260L-364 261M-364 261L-371 261M-371 261L-372 262M-372 262L-379 271M-379 271L-384 282M-384 282L-384 286M-419 307L-406 311L-399 309M-419 307L-431 306M-431 306L-457 298M-457 298L-462 285M-457 298L-470 300M-470 300L-487 301M-462 285L-462 284M-487 301L-506 310M-487 301L-500 295M-500 295L-501 295M-500 295L-501 293M-501 293L-501 295M-501 293L-505 275M-505 275L-506 273M-508 311L-523 318M-508 311L-506 310M-506 310L-507 314L-504 316M-506 310L-501 295M-477 318L-478 318M-477 318L-455 317L-449 328M-449 328L-447 335L-436 339M-416 337L-415 338M-416 337L-434 339M-434 339L-434 340M-434 339L-436 339M-436 339L-434 340M-434 340L-436 346L-419 353M-419 353L-411 348L-415 338M-478 318L-480 319M-480 319L-479 327M-480 319L-488 322M-488 322L-493 319M-493 319L-504 316M-529 323L-534 330L-532 337M-529 323L-523 318M-523 318L-551 322L-554 326M-523 318L-531 307M-531 307L-542 310L-550 307M-550 307L-556 303M-556 303L-556 286M-556 286L-556 284M-556 284L-551 273M-551 273L-549 272M-551 273L-550 271M-550 271L-549 272M-550 271L-555 255L-553 246M-532 337L-526 343L-526 349M-526 349L-527 352M-526 349L-528 350M-528 350L-527 352M-528 350L-529 351M-529 351L-531 351M-531 351L-529 355M-531 351L-538 348M-529 355L-534 361L-530 365M-529 355L-530 365M-529 355L-527 352M-530 365L-539 383L-526 397L-513 401L-494 388M-494 388L-489 385M-489 385L-470 380L-467 372M-467 372L-467 370M-467 370L-481 361M-481 361L-472 342M-472 342L-472 339M-472 339L-472 336M-472 336L-480 333M-480 333L-479 327M-399 309L-397 307M-397 307L-395 297L-386 294L-384 288M-384 288L-384 286M-384 288L-383 286M-383 286L-384 286M-383 286L-372 277M-372 277L-369 276M-369 276L-367 276M-367 276L-359 275L-348 263M-348 263L-349 261M-348 263L-347 262M-347 262L-335 264L-318 260L-311 264L-300 285M-347 262L-349 261M-349 261L-354 260M-300 285L-294 291M-294 291L-286 294L-264 288L-259 274L-260 253M-294 291L-293 288L-306 267M-306 267L-307 261L-304 258L-260 253M-260 253L-251 253M-260 253L-257 250M-257 250L-251 246M-251 246L-245 243M-245 243L-241 242M-241 242L-239 241M-239 241L-234 241L-223 250M-223 250L-223 251M-223 250L-221 250M-221 250L-223 251M-221 250L-217 250M-217 250L-198 254M-217 250L-207 242L-205 229M-205 229L-203 220M-198 254L-190 244M-190 244L-183 248L-168 244M-168 244L-161 248L-156 245M-156 245L-155 237L-148 234M-148 234L-143 231L-139 222M-139 222L-137 216M-139 222L-138 216M-138 216L-137 216M-138 216L-137 215M-137 215L-137 216M-137 215L-135 201L-145 193M-145 193L-147 192M-145 193L-146 190M-146 190L-147 191M-146 190L-134 179M-134 179L-155 177M-134 179L-130 178M-130 178L-126 179M-130 178L-116 166L-109 151M-109 151L-139 143L-141 138M-109 151L-100 146M-100 146L-98 139L-89 135M-100 146L-85 141M-85 141L-80 140M-85 141L-85 135M-85 135L-89 135M-85 135L-85 134M-85 134L-80 134M-85 134L-85 127M-85 127L-85 125M-85 127L-89 127M-89 127L-89 135M-89 127L-100 121L-113 121M-113 121L-120 122M-113 121L-99 117L-87 121M-87 121L-85 125M-87 121L-87 117L-77 117L-75 125M-75 125L-75 134M-75 125L-80 125M-80 125L-80 134M-80 125L-85 125M-80 134L-80 140M-80 134L-75 134M-75 134L-77 139M-77 139L-80 153L-92 166L-86 176L-87 181L-103 185L-123 181M-77 139L-80 140M-123 181L-126 179M-120 122L-123 123M-120 122L-122 120M-122 120L-123 123M-122 120L-130 111L-132 101L-150 91M-150 91L-152 90M-150 91L-149 88M-149 88L-152 90M-149 88L-147 86M-147 86L-145 84M-145 84L-132 77L-134 71L-129 65M-108 53L-112 55M-108 53L-104 41M-104 41L-88 35M-88 35L-87 34M-87 34L-84 32M-84 32L-77 25M-77 25L-69 20M-98 10L-100 11M-98 10L-85 1M-85 1L-78 -4M-78 -4L-68 -10L-53 -9L-47 -5L-47 3M-47 3L-49 6M-49 6L-69 20M-38 7L-39 9M-38 7L-36 -8M-36 -8L-38 -16L-48 -24M-48 -24L-50 -24M-50 -24L-64 -20M-64 -20L-72 -19L-83 -8L-93 -8L-101 -1L-109 -3M-109 -3L-112 -9L-110 -17M-110 -17L-102 -12L-91 -23L-67 -34M-110 -17L-103 -43L-113 -47M-113 -47L-127 -25L-133 -26L-132 -33L-143 -33M-143 -33L-162 -43M-162 -43L-162 -38M-252 -62L-250 -62M-252 -62L-262 -54L-262 -36M-262 -36L-266 -25L-264 -13L-267 -8M-267 -8L-268 -6M-268 -6L-276 4L-276 20L-271 29L-235 31M-235 31L-230 32M-230 32L-229 33M-197 38L-201 44M-197 38L-191 35L-184 44M-184 44L-183 44M-184 44L-183 43M-183 43L-183 44M-183 43L-183 41M-183 41L-180 37M-180 37L-176 40M-170 -38L-166 -36M-170 -38L-187 -36L-191 -47L-196 -49M-196 -49L-211 -47L-231 -51L-250 -62M-166 -36L-163 -34M-166 -36L-162 -38M-162 -38L-162 -34M-162 -34L-162 -32M-162 -34L-163 -34M-163 -34L-162 -32M-162 -32L-163 -17L-157 -15M-157 -15L-155 -16M-155 -16L-132 -15L-127 -2M-127 -2L-126 -2M-126 -2L-119 1M-119 1L-117 4M-117 4L-113 10M-113 10L-112 11M-112 11L-100 11M-144 54L-131 61M-144 54L-146 54M-146 54L-154 56L-162 51M-162 51L-171 43M-171 43L-176 40M-176 40L-179 43M-179 43L-180 45M-180 45L-183 44M-172 83L-174 84M-172 83L-164 83M-164 83L-165 92L-160 98L-164 104M-164 83L-152 90M-164 104L-164 110M-174 84L-182 80M-182 80L-183 78M-183 78L-191 68M-191 68L-194 68M-191 68L-193 66M-193 66L-194 68M-193 66L-201 44M-201 44L-212 47L-220 41L-227 42L-229 33M-194 68L-202 76L-212 76L-218 81M-194 170L-193 169M-194 170L-200 141M-200 141L-198 138M-198 138L-161 122M-161 122L-160 121M-161 122L-159 121M-159 121L-149 122L-143 129M-159 121L-160 121M-160 121L-163 113M-143 129L-141 138M-143 129L-137 127M-137 127L-141 138M-137 127L-123 123M-193 169L-192 169M-192 169L-158 176M-158 176L-156 177M-156 177L-155 178M-156 177L-155 177M-155 177L-155 178M-155 178L-149 190M-149 190L-150 192M-149 190L-148 191M-148 191L-147 192M-148 191L-147 191M-147 191L-147 192M-147 192L-150 192M-150 192L-172 202M-172 202L-174 204M-172 202L-174 202M-174 202L-174 204M-174 202L-183 203L-183 207M-183 207L-194 209L-200 218M-183 207L-174 208L-174 204M-131 61L-129 63M-131 61L-127 61M-127 61L-128 63M-127 61L-112 55M-67 -34L-56 -46M-56 -46L-52 -53M-52 -53L-35 -58M-35 -58L-33 -58M-35 -58L-33 -59M-33 -59L-33 -58M-33 -59L-30 -62M-30 -62L-30 -64M-30 -62L-28 -62M-28 -62L-24 -60M-28 -62L-30 -64M-30 -64L-34 -76M-34 -76L-27 -79M-27 -79L-26 -78M-27 -79L-26 -80M-26 -80L-26 -78M-26 -80L-26 -81M-26 -81L-26 -83M-26 -81L-27 -84M-27 -84L-26 -83M-27 -84L-23 -90M-23 -90L-22 -89M-23 -90L-22 -91M-22 -91L-22 -89M-22 -91L-22 -97L-4 -108M-4 -108L-4 -110M-4 -110L-3 -111M65 -140L63 -138M65 -140L68 -142M68 -142L70 -142M70 -142L78 -135L80 -119M80 -119L79 -105M143 -122L143 -120M143 -122L146 -127M146 -127L152 -136L151 -155L161 -161L175 -152M175 -152L177 -153M177 -153L183 -160L201 -171M201 -171L203 -172M203 -172L209 -176M209 -176L210 -176M210 -176L216 -165M240 -164L251 -148M240 -164L230 -174M230 -174L229 -174M229 -174L226 -172M226 -172L219 -165M219 -165L217 -165M217 -165L216 -165M212 -106L216 -104L212 -98L220 -88L222 -75M212 -106L191 -101M191 -101L189 -100M189 -100L182 -94M182 -94L182 -86M162 -89L160 -86M162 -89L148 -101M148 -101L147 -101M147 -101L142 -115M142 -115L151 -123L175 -124L178 -127M142 -115L143 -120M160 -86L156 -50M156 -50L156 -49M156 -50L155 -49M155 -49L156 -49M155 -49L152 -49M152 -49L151 -47M152 -49L150 -49M150 -49L151 -47M150 -49L124 -45L118 -38L111 -36M111 -36L110 -35M111 -36L109 -36M109 -36L110 -35M109 -36L103 -40M103 -40L96 -40M96 -40L94 -39M96 -40L95 -40M95 -40L94 -39M95 -40L87 -48L83 -67L88 -89L83 -100M83 -100L81 -99M83 -100L80 -101M80 -101L81 -99M80 -101L79 -105M81 -99L66 -88L52 -89L49 -95M49 -95L48 -96M49 -95L49 -97M49 -97L48 -96M49 -97L42 -101M42 -101L30 -100L19 -94L10 -78L2 -74L24 -55M42 -101L38 -108L27 -110M27 -110L24 -115M24 -115L22 -116M24 -115L24 -117M24 -117L22 -116M24 -117L31 -121L47 -120M47 -120L48 -121M48 -121L56 -134L63 -138M22 -116L17 -112M17 -112L9 -109L-2 -110M-2 -110L-3 -111M24 -55L25 -54M24 -55L25 -55M24 -55L25 -56M25 -56L25 -55M25 -56L24 -62L30 -71M30 -71L29 -72M30 -71L30 -73M30 -73L29 -72M30 -73L35 -78L35 -87M29 -72L14 -57L4 -57M4 -57L22 -47M4 -57L-12 -58M-12 -58L-13 -57M-12 -58L-14 -58M-14 -58L-13 -57M-14 -58L-15 -58M-15 -58L-20 -58M-15 -58L-20 -62M-20 -62L-21 -64M-20 -62L-22 -62M-22 -62L-23 -61M-22 -62L-21 -64M-21 -64L-26 -78M-23 -61L-23 -60M-23 -61L-24 -60M-24 -60L-23 -60M-23 -60L-22 -59M-22 -59L-22 -58M-22 -59L-20 -58M-20 -58L-22 -58M-22 -58L-27 -57M-27 -57L-29 -57M-29 -57L-33 -58M-6 -37L4 -23M-6 -37L-13 -49L-13 -57M4 -23L5 -22M22 -47L50 -37M22 -47L25 -54M25 -54L25 -55M50 -37L50 -36M50 -37L51 -36M51 -36L50 -36M51 -36L71 -41L81 -38L94 -39M50 -36L43 -28M43 -28L43 -27M43 -28L41 -27M41 -27L21 -16L20 -9L9 -3M41 -27L43 -27M43 -27L44 -25M44 -25L45 -18M44 -25L50 -24M50 -24L45 -18M50 -24L63 -24L68 -21L71 -10L79 0L78 10M78 10L78 12M78 10L75 12M75 12L67 19L66 25M75 12L78 12M78 12L79 21M79 21L79 23M79 21L80 22M80 22L79 23M80 22L94 10L104 11L114 4M114 4L115 4M114 4L115 3M115 3L115 4M115 3L123 -5M123 -5L124 -5M123 -5L124 -7M124 -7L124 -5M124 -7L127 -14M127 -14L127 -15M127 -14L126 -16M126 -16L127 -15M126 -16L124 -21M124 -21L120 -24M124 -21L126 -26M126 -26L120 -24M126 -26L141 -32M141 -32L143 -30M141 -32L143 -33M143 -33L143 -30M143 -33L143 -39L151 -42L151 -47M143 -30L141 -21M141 -21L142 -20M141 -21L140 -20M140 -20L127 -15M140 -20L142 -20M142 -20L159 -14L166 -7M166 -7L168 -6M166 -7L168 -8M168 -8L168 -6M168 -8L175 -11M175 -11L177 -10M165 -47L156 -49M165 -47L166 -48M166 -48L177 -57M177 -57L179 -57M177 -57L178 -59M178 -59L179 -57M178 -59L182 -86M225 -60L224 -50M225 -60L224 -69M224 -69L228 -72M224 -69L222 -75M222 -75L228 -72M228 -72L236 -74M236 -74L247 -72M247 -72L247 -65L257 -53M247 -72L250 -75M250 -75L253 -83M253 -83L254 -85M254 -85L252 -93M252 -93L245 -101M245 -101L239 -117L240 -123M240 -123L246 -127L249 -139M249 -139L250 -140M249 -139L249 -142M249 -142L250 -140M249 -142L251 -148M275 -134L274 -133M275 -134L280 -143M280 -143L287 -149M287 -149L289 -142L302 -144L296 -139L280 -105M280 -105L283 -93M270 -128L274 -133M270 -128L260 -132M260 -132L258 -133M258 -133L250 -140M283 -93L288 -80L286 -76M286 -76L285 -75M285 -75L285 -69M285 -69L282 -63L277 -63M285 -69L296 -57L298 -43L293 -41M293 -41L292 -41M293 -41L292 -42M292 -42L292 -41M292 -42L266 -50L260 -47M260 -47L258 -36M260 -47L258 -52M258 -52L258 -53M258 -52L257 -53M257 -53L258 -53M258 -53L258 -55M258 -55L259 -56M259 -56L277 -63M258 -36L267 -27M267 -27L270 -18M270 -18L273 1L256 18M270 -18L285 -35L285 -39L292 -41M256 18L255 20M256 18L254 18M254 18L255 20M254 18L233 6L217 9M217 9L216 10M217 9L216 9M216 9L216 10M216 9L212 2L196 -6M196 -6L183 -5L177 -10M196 -6L194 -14L199 -20M199 -20L207 -21L208 -30M189 -50L179 -57M189 -50L200 -46L206 -37M206 -37L208 -32M206 -37L224 -50M208 -32L208 -30M216 10L215 17L204 20M204 20L203 21M204 20L202 20M202 20L203 21M202 20L190 19L183 14L177 15M177 15L172 12M172 12L168 -6M183 44L169 45M183 44L187 40M187 40L189 40M187 40L188 39M188 39L189 40M188 39L192 28L203 21M189 40L203 42M203 42L200 51L211 61L212 90M203 42L205 37L210 36L216 46L230 44M230 44L232 44M230 44L238 38L253 35M253 35L259 41L263 60M253 35L255 20M263 60L259 73M252 60L245 48L234 44M252 88L248 93M252 88L259 85M259 85L261 90M259 85L271 80M259 85L259 75M259 75L259 73M259 75L260 74M260 74L268 74L271 80M260 74L259 73M271 80L273 85M273 85L277 93M273 85L261 90M261 90L264 98M264 98L267 114M264 98L255 99L248 94M264 98L277 93M277 93L283 108M283 108L280 110M283 108L285 108L287 117M287 117L283 129M287 117L282 118M282 118L280 119M282 118L280 110M280 110L271 111L271 114M271 114L271 121M271 114L267 114M271 114L277 117M271 114L267 114M267 114L267 121M267 114L261 114M267 114L261 114M261 114L262 121M261 114L261 126M261 114L250 114M261 114L250 114M250 114L250 118M250 114L241 114M250 114L241 114M241 114L241 118M241 114L236 114M241 114L237 113M237 113L236 114M237 113L236 112M236 112L235 113M236 112L234 111M234 111L235 113M234 111L233 110M233 110L216 96M216 96L208 103M216 96L247 94M216 96L212 90M212 90L196 92M196 92L190 96L184 93M184 93L181 91M181 91L173 77M173 77L159 64M159 64L158 64M159 64L159 63M159 63L158 64M159 63L168 46M168 46L169 45M168 46L166 45M166 45L169 45M166 45L155 47M155 47L148 45L141 36M141 36L141 34M141 34L137 23L125 15L122 5M122 5L123 4M122 5L122 4M122 4L123 4M122 4L115 4M123 4L124 -5M147 80L147 82M147 80L158 64M147 82L151 91L149 103M149 103L148 104M149 103L150 106M150 106L149 109M150 106L148 104M148 104L135 109L135 116M135 116L137 119L133 123M135 116L145 119L145 126M133 123L132 129M81 88L81 90M81 88L81 83M81 83L85 65L83 58L66 57L59 53M59 53L58 52M58 52L73 38L79 23M7 34L6 32M7 34L8 33M8 33L21 29L26 22L42 24L48 32L54 29L62 32L65 28M8 33L6 32M6 32L1 23M1 23L-0 23M1 23L1 22M1 22L-0 23M1 22L8 -2M8 -2L9 -3M8 -2L8 -4M8 -4L9 -3M8 -4L5 -22M-0 23L-16 20L-33 30M-33 30L-33 31M-33 31L-36 36L-34 46L-45 51M-45 51L-60 51L-68 39M-68 39L-68 38M-68 38L-55 30M-55 30L-39 9M65 28L64 26M65 28L66 25M66 25L64 26M64 26L56 8L43 -3L45 -18M81 90L82 100L92 106L92 114M92 114L92 115M92 114L93 115M93 115L101 119L116 116M93 115L92 115M92 115L94 123L104 131L119 157L128 161M128 161L129 161M129 161L132 161M132 161L133 161M144 144L154 141M144 144L143 143M143 143L137 135M137 135L132 131M125 126L127 127M125 126L124 125M124 125L123 124M123 124L122 123M122 123L116 116M127 127L128 128M128 128L129 129M129 129L132 131M129 129L132 129M132 129L132 131M154 141L155 142M154 141L155 140M155 140L155 142M155 140L155 119L149 113M149 113L149 109M155 142L162 156L170 163M170 163L160 173M170 163L177 164M177 164L179 163M179 163L195 156M195 156L206 137M206 137L207 131M206 137L212 132M212 132L212 131M212 132L214 132M214 132L229 137M214 132L212 131M212 131L208 130M208 130L207 131M208 130L207 129M207 129L207 131M207 129L208 103M229 137L227 150L239 151L248 147M229 137L235 139M235 139L248 147M235 139L240 131M240 131L251 134M240 131L241 124M241 124L250 126M241 124L241 118M241 118L250 118M250 118L250 126M250 126L252 126M252 126L251 134M252 126L261 126M261 126L262 129M261 126L262 129M261 126L262 121M262 121L267 121M267 121L271 121M271 121L271 124M271 124L275 131M271 124L262 129M271 124L274 124M274 124L279 126M274 124L277 117M277 117L280 119M280 119L279 126M279 126L275 131M279 126L283 129M283 129L278 134M278 134L277 135M278 134L275 131M277 135L277 138M277 135L276 137M276 137L271 140M276 137L277 138M277 138L273 142M273 142L271 142M273 142L272 140M272 140L271 142M272 140L271 140M271 140L270 140M270 140L269 140M270 140L262 129M262 129L262 132M262 132L269 140M262 132L258 135M258 135L259 143M258 135L250 137M258 135L257 133M250 137L249 147M250 137L251 134M249 147L259 144M249 147L248 147M259 144L260 142M259 144L259 143M259 143L260 142M260 142L265 142M265 142L271 142M265 142L269 140M269 140L271 142M163 176L163 178M163 176L160 173M160 173L159 173M160 173L160 173M160 173L159 173M159 173L146 170L133 161M163 178L166 188L182 199M182 199L172 207L163 206L159 211L153 211M247 94L248 94M247 94L248 93M248 93L248 94M235 113L236 114M120 -24L110 -35M48 -96L35 -89M-22 -89L-26 -83M-232 268L-233 269M-232 268L-226 254M-226 254L-223 251M-250 254L-241 265L-233 269M-250 254L-251 253M-599 330L-599 332M-601 332L-603 341M-601 332L-600 332M-600 332L-599 332M-599 332L-590 336L-578 323M-578 323L-571 318M-603 341L-604 344M-604 344L-609 362M-609 362L-611 371L-622 371L-634 368L-631 361M-609 362L-608 353L-613 350L-609 345L-611 340L-626 344L-628 339L-633 344M-633 344L-635 354L-625 349L-624 359L-616 361L-620 365L-631 361M-631 361L-636 363L-637 368L-628 381M-628 381L-617 376';

window.TrainMap = function (esc) {
    'use strict';
    var $ = function (id) { return document.getElementById(id); };
    var T = {}, conf = {}, data = null, now = { trains: [], taken: [], mine: [] }, own = null, next = null, cab = false, wanted = true, open = false, big = null, mini = null;
    var EM = 16, MW = 304, MH = 160;     // sizes in here are pixels of a 1080 screen, written as em (16 of them)

    function U(x, y) { return [x / 10, -y / 10]; }     // the map's units: 10 metres, y down
    function lineOf(p) { var s = ''; for (var i = 0; i < p.length; i += 2) s += (i ? 'L' : 'M') + p[i] / 10 + ' ' + -p[i + 1] / 10; return s; }
    function em(v) { return (v / EM).toFixed(3) + 'em'; }

    // the piece of map that holds these points, in a panel of this shape
    function boxOf(pts, ratio, room) {
        var x0 = 1e9, x1 = -1e9, y0 = 1e9, y1 = -1e9;
        pts.forEach(function (p) { x0 = Math.min(x0, p[0]); x1 = Math.max(x1, p[0]); y0 = Math.min(y0, p[1]); y1 = Math.max(y1, p[1]); });
        var w = Math.max((x1 - x0) * room, 60), h = Math.max((y1 - y0) * room, 40);
        if (ratio) { if (w / h < ratio) w = h * ratio; else h = w / ratio; }
        return { x: (x0 + x1) / 2 - w / 2, y: (y0 + y1) / 2 - h / 2, w: w, h: h };
    }

    // every name beside its dot, on the side where it covers no other name or dot and as little of the line as can be
    function names(all, box, u, size, line) {
        var taken = all.map(function (m) { return [m.at[0] - 8 * u, m.at[1] - 8 * u, m.at[0] + 8 * u, m.at[1] + 8 * u]; }), dots = [];
        line.forEach(function (p, i) {
            if (!i || p[2]) return;
            var a = line[i - 1], n = Math.max(1, Math.ceil(Math.hypot(p[0] - a[0], p[1] - a[1]) / (6 * u)));
            for (var k = 0; k < n; k++) dots.push([a[0] + (p[0] - a[0]) * k / n, a[1] + (p[1] - a[1]) * k / n]);
        });
        return all.map(function (m, i) {
            var s = size * u, wide = m.label.length * s * .66, cx = m.at[0], cy = m.at[1], best = null, least = 1e9;
            [[cx + 13 * u, cy + s * .35, 'start', cx + 13 * u], [cx - 13 * u, cy + s * .35, 'end', cx - 13 * u - wide], [cx, cy - 13 * u, 'middle', cx - wide / 2], [cx, cy + 13 * u + s * .75, 'middle', cx - wide / 2]].forEach(function (q) {
                var r = [q[3], q[1] - s * .8, q[3] + wide, q[1] + s * .25];
                var cost = dots.filter(function (d) { return d[0] > r[0] - 3 * u && d[0] < r[2] + 3 * u && d[1] > r[1] - 3 * u && d[1] < r[3] + 3 * u; }).length;
                if (taken.some(function (t, k) { return k !== i && r[0] < t[2] && r[2] > t[0] && r[1] < t[3] && r[3] > t[1]; })) cost += 1000;
                if (r[0] < box.x || r[2] > box.x + box.w || r[1] < box.y || r[3] > box.y + box.h) cost += 5000;
                if (cost < least) { least = cost; best = { x: q[0], y: q[1], anchor: q[2], r: r }; }
            });
            taken.push(best.r);
            return { m: m, s: s, at: best };
        });
    }

    var LOCO = '<svg viewBox="0 0 26 18"><path d="M2 3h8v2h9V1h3v4h1.5v6H2zM4 5v3h4V5z" fill-rule="evenodd"></path><circle cx="6" cy="13.5" r="3.3"></circle><circle cx="14" cy="14" r="2.6"></circle><circle cx="20.5" cy="14" r="2.6"></circle></svg>';
    var YOU = '<svg viewBox="-12 -12 24 24"><path d="M0 -10L7.5 8L0 4L-7.5 8Z"></path></svg>';

    // arrows along the line, on the right of the train: where it comes back over the same rails they stand on the other side
    function arrows(d, u, named) {
        var s = '', put = [], left = 24, stops = d.stops.map(function (t) { return U(t.x, t.y); });
        d.sections.forEach(function (c) {
            for (var i = 2; i < c.p.length; i += 2) {
                var a = U(c.p[i - 2], c.p[i - 1]), b = U(c.p[i], c.p[i + 1]), l = Math.hypot(b[0] - a[0], b[1] - a[1]) / u;
                if (!l) continue;
                var dx = (b[0] - a[0]) / l / u, dy = (b[1] - a[1]) / l / u, at = left;
                for (; at <= l; at += 48) {
                    var x = a[0] + (dx * at - dy * 9) * u, y = a[1] + (dy * at + dx * 9) * u;
                    if (stops.some(function (p) { return Math.hypot(p[0] - x, p[1] - y) < 16 * u; }) || named.some(function (n) { var r = n.at.r; return x > r[0] - 4 * u && x < r[2] + 4 * u && y > r[1] - 4 * u && y < r[3] + 4 * u; })) continue;
                    if (put.some(function (p) { var n = Math.hypot(p[0] - x, p[1] - y); return n < 9 * u || n < 30 * u && p[2] * dx + p[3] * dy > .3; })) continue;
                    put.push([x, y, dx, dy]);
                    s += '<path class="m-way" transform="translate(' + x + ' ' + y + ') rotate(' + (Math.atan2(dy, dx) * 180 / Math.PI).toFixed(1) + ') scale(' + u + ')" d="M-5 -5.5L6 0L-5 5.5Z"></path>';
                }
                left = at - l;
            }
        });
        return s;
    }

    // One map: the drawing (an svg), and the trains over it. Everything lies on `el`, which can be slid as a whole.
    // still: no trains, and an arrow for the way it goes; still.here is the station one stands at
    function Sheet(el, box, u, size, data, still) {
        var s = '<path class="m-road" stroke-width="' + 1.6 * u + '" d="' + ROADS + '"></path>', line = [];
        s += '<path class="m-rail" stroke-width="' + 2 * u + '" d="' + data.rails.map(lineOf).join('') + '"></path>';
        data.sections.forEach(function (c) {
            s += '<path class="m-line" data-b="' + c.b + '" stroke-width="' + 4 * u + '" d="' + lineOf(c.p) + '"></path>';
            for (var i = 0; i < c.p.length; i += 2) { var q = U(c.p[i], c.p[i + 1]); q[2] = !i; line.push(q); }
        });
        data.towers.forEach(function (t) {
            var p = U(t.x, t.y);
            s += '<path class="m-water" stroke-width="' + u + '" transform="translate(' + p + ') scale(' + u + ')" d="M0 -8C4 -2 5 0 5 2.5A5 5 0 0 1 -5 2.5C-5 0 -4 -2 0 -8Z"></path>';
        });
        data.lamps.forEach(function (l) {      // beside the rails, on the right of whoever comes up to it
            var p = U(l.x, l.y), off = 11 * u;
            s += '<circle class="m-lamp" r="' + 5.5 * u + '" stroke-width="' + 1.6 * u + '" cx="' + (p[0] + l.dy / 100 * off) + '" cy="' + (p[1] + l.dx / 100 * off) + '"></circle>';
        });
        var named = names(data.stops.map(function (t) { return { label: t.name.replace(/ Station$/, ''), at: U(t.x, t.y), id: t.id, on: t.n || !data.sections.length }; }).filter(function (m) {   // a station off the route may lie off the sheet
            return m.on || m.at[0] > box.x && m.at[0] < box.x + box.w && m.at[1] > box.y && m.at[1] < box.y + box.h;
        }), box, u, size, line);
        if (still) s += arrows(data, u, named);
        named.forEach(function (n) {
            s += '<g class="m-stop' + (n.m.on ? '' : ' is-off') + '" data-id="' + esc(n.m.id) + '"><circle r="' + (n.m.on ? 6 : 4) * u + '" stroke-width="' + 2 * u + '" cx="' + n.m.at[0] + '" cy="' + n.m.at[1] + '"></circle><text x="'
                + n.at.x + '" y="' + n.at.y + '" font-size="' + n.s + '" stroke-width="' + 4 * u + '" text-anchor="' + n.at.anchor + '">' + esc(n.m.label) + '</text></g>';
        });
        el.innerHTML = '<svg viewBox="' + [box.x, box.y, box.w, box.h].join(' ') + '" style="width:' + em(box.w / u) + ';height:' + em(box.h / u) + '">' + s + '</svg>';
        var me = this;
        me.el = el; me.box = box; me.u = u; me.trains = {};
        me.lines = [].slice.call(el.querySelectorAll('.m-line')); me.lamps = [].slice.call(el.querySelectorAll('.m-lamp')); me.stops = [].slice.call(el.querySelectorAll('.m-stop'));
        me.place = function (e, x, y) { var p = U(x, y); e.style.transform = 'translate(' + em((p[0] - box.x) / u) + ',' + em((p[1] - box.y) / u) + ')'; };
        me.state = function () {
            if (still) return me.next();
            var red = {}, mine = {};
            now.taken.forEach(function (b) { red[b] = true; }); now.mine.forEach(function (b) { mine[b] = true; });
            me.lines.forEach(function (p) { var b = p.dataset.b, c = 'm-line' + (red[b] ? ' is-red' : mine[b] ? ' is-mine' : ''); if (p._c !== c) { p._c = c; p.setAttribute('class', c); } });
            me.lamps.forEach(function (p, i) {     // a signal speaks for every section up to the next one
                var to = data.lamps[i + 1] ? data.lamps[i + 1].s : data.sections.length + 1, stop = false;
                for (var k = data.lamps[i].s; k < to; k++) stop = stop || red[data.sections[k - 1].b];
                var c = 'm-lamp' + (stop ? ' is-red' : ''); if (p._c !== c) { p._c = c; p.setAttribute('class', c); }
            });
            var here = {};
            now.trains.forEach(function (t) {
                var e = me.trains[t.id], fresh = !e;
                here[t.id] = true;
                if (fresh) {
                    e = me.trains[t.id] = document.createElement('div');
                    e.className = 'm-train' + (t.auto ? ' is-auto' : ''); e.innerHTML = '<i>' + LOCO + '</i><b>' + esc(t.name) + '</b>';
                    el.appendChild(e);
                }
                e.classList.toggle('is-wait', !!t.wait);
                me.place(e, t.x, t.y);
            });
            for (var id in me.trains) if (!here[id]) { me.trains[id].remove(); delete me.trains[id]; }
            me.next();
        };
        me.next = function () { me.stops.forEach(function (g) { g.classList.toggle(still ? 'is-here' : 'is-next', g.dataset.id === (still ? still.here : next)); }); };
        me.state();
    }

    // ── the small one ────────────────────────────────────────────────
    function slide() {
        if (!mini || !own) return;
        var p = U(own.x, own.y), b = mini.box, u = mini.u;
        mini.el.style.transform = 'translate(' + em(MW / 2 - (p[0] - b.x) / u) + ',' + em(MH / 2 - (p[1] - b.y) / u) + ')';
        turn($('m-own'));
        // the next stop, when it is off this piece of map: a mark at the edge, the way it lies
        var s = data.stops.filter(function (t) { return t.id === next; })[0], q = s && U(s.x, s.y), dx = q ? (q[0] - p[0]) / u : 0, dy = q ? (q[1] - p[1]) / u : 0;
        var k = Math.max(Math.abs(dx) / (MW / 2 - 14), Math.abs(dy) / (MH / 2 - 14)), e = $('m-edge');
        e.classList.toggle('hidden', !(k > 1));
        if (k > 1) e.style.transform = 'translate(' + em(MW / 2 + dx / k) + ',' + em(MH / 2 + dy / k) + ') rotate(' + (Math.atan2(dx, -dy) * 180 / Math.PI).toFixed(1) + 'deg)';
    }
    function turn(e) { e.firstChild.style.transform = 'rotate(' + (Math.atan2(own.dx, own.dy) * 180 / Math.PI).toFixed(1) + 'deg)'; }
    function showMini() {
        var on = !!(conf.Enabled && wanted && cab && data && own && !open);
        $('mini').classList.toggle('hidden', !on);
        $('hud').classList.toggle('has-map', !!(conf.Enabled && wanted && cab && data));      // room over it in a top corner; stays while the large one is open
        if (on && !mini) {
            var pts = [];
            data.rails.concat(data.sections.map(function (c) { return c.p; })).forEach(function (p) { for (var i = 0; i < p.length; i += 2) pts.push(U(p[i], p[i + 1])); });
            mini = new Sheet($('m-layer'), boxOf(pts, 0, 1.1), Math.max(400, Number(conf.Range) || 2400) / 10 / MW, 13, data);
        }
        if (on) { place(); slide(); }
    }
    // over the dashboard; beside or under it when it was dragged too near the top
    function place() {
        var h = $('hud').getBoundingClientRect(), m = $('mini'), w = m.offsetWidth * 1.05, t = m.offsetHeight * 1.04, left = h.left, right = window.innerWidth - h.right, under = window.innerHeight - h.bottom;
        var at = h.top >= t ? 'is-over' : left >= w && left >= right ? 'is-left' : right >= w ? 'is-right' : under >= t ? 'is-under' : 'is-over';
        if (left > right) at += ' to-right';
        m.className = 'mini ' + (m.classList.contains('hidden') ? 'hidden ' : '') + at + (h.top + h.height / 2 > window.innerHeight / 2 ? ' is-low' : '') + (conf.Paper ? ' m-paper' : '');
    }

    // ── the large one ────────────────────────────────────────────────
    function drawBig() {
        var el = $('bigmap'), rem = parseFloat(getComputedStyle(document.documentElement).fontSize) / EM, W = window.innerWidth, H = window.innerHeight, gap = 18 * rem;
        var h = $('hud').getBoundingClientRect(), w = Math.min(1250 * rem, W - 2 * gap), t = H * .82, x = (W - w) / 2, y = (H - t) / 2;
        if (h.width && x < h.right + gap && x + w > h.left - gap && y < h.bottom + gap && y + t > h.top - gap) {     // clear of the dashboard
            var left = h.left - 2 * gap, right = W - h.right - 2 * gap, over = h.top - 2 * gap, under = H - h.bottom - 2 * gap;
            if (Math.max(left, right) >= W * .45) {
                w = Math.min(w, Math.max(left, right));
                x = left >= right ? Math.min(x, h.left - gap - w) : Math.max(x, h.right + gap);
                x = Math.max(gap, Math.min(W - gap - w, x));
            } else if (Math.max(over, under) >= H * .35) {
                t = Math.min(t, Math.max(over, under)); y = over >= under ? gap : h.bottom + gap;
            }
        }
        el.style.cssText = 'left:' + x + 'px;top:' + y + 'px;width:' + w + 'px;height:' + t + 'px';
        el.className = 'bigmap' + (conf.Paper ? ' m-paper' : '');
        var view = $('b-view'), vw = view.clientWidth / rem, vh = view.clientHeight / rem, pts = [];
        data.sections.forEach(function (c) { for (var i = 0; i < c.p.length; i += 2) pts.push(U(c.p[i], c.p[i + 1])); });
        data.stops.forEach(function (s) { if (s.n || !data.sections.length) pts.push(U(s.x, s.y)); });
        if (own) pts.push(U(own.x, own.y));
        var box = boxOf(pts, vw / vh, 1.2);
        big = new Sheet($('b-layer'), box, box.w / vw, 16, data);
        big.own = document.createElement('div');
        big.own.className = 'm-train is-own'; big.own.innerHTML = '<i>' + YOU + '</i>';
        $('b-layer').appendChild(big.own);
        ownBig();
    }
    function ownBig() { if (big && own) { big.place(big.own, own.x, own.y); turn(big.own.firstChild); } }
    function key(c, text) { return '<span class="k-' + c + '"><i></i>' + esc(text) + '</span>'; }
    // other trains are listed only while one of them can be seen on this map
    function seen(auto, wait) {
        var b = big && big.box;
        return !!b && now.trains.some(function (t) { var p = U(t.x, t.y); return !!t.auto === auto && !!t.wait === !!wait && p[0] >= b.x && p[0] <= b.x + b.w && p[1] >= b.y && p[1] <= b.y + b.h; });
    }
    function legend() {
        var html = key('own', T.map_you) + (seen(false) ? key('job', T.map_others) : '') + (seen(true) ? key('auto', T.map_auto) : '') + (seen(true, true) ? key('wait', T.map_waiting) : '') + (data.sections.length ? key('mine', T.map_yours) + key('clear', T.map_clear) + key('red', T.map_taken) : '')
            + (data.towers.length ? key('water', T.map_water) : '') + '<b>' + esc(String(T.map_close || '').replace('%s', conf.Key)) + '</b>';
        if ($('b-key')._t !== html) $('b-key').innerHTML = $('b-key')._t = html;
    }
    function setOpen(on) {
        on = !!(on && conf.Enabled && data);
        if (on === open) return;
        open = on;
        $('bigmap').classList.toggle('hidden', !on);
        if (on) { drawBig(); legend(); } else { big = null; $('b-layer').innerHTML = ''; }
        showMini();
    }

    // ── beside the conductor's window: the route being looked at ─────
    var shown = null;
    function plan(p) {
        var el = $('plan'), win = $('win');
        win.classList.toggle('has-plan', !!p); el.classList.toggle('hidden', !p);
        shown = p;
        if (!p) { el._k = null; return; }
        el.className = 'plan' + (conf.Paper ? ' m-paper' : '');
        el.style.height = win.offsetHeight + 'px';
        $('p-name').textContent = p.name; $('p-next').textContent = p.text;
        var rem = parseFloat(getComputedStyle(document.documentElement).fontSize) / EM, d = p.data;
        $('p-key').innerHTML = key('here', T.map_here) + (p.free ? '' : key('way', T.map_way)) + (d && d.towers.length ? key('water', T.map_water) : '');
        var view = $('p-view'), vw = view.clientWidth / rem, vh = view.clientHeight / rem, k = [p.key, p.here, vw, vh, !!d].join();
        if (el._k === k) return;
        el._k = k;
        if (!d) { $('p-layer').innerHTML = ''; return; }
        var pts = [];
        d.sections.forEach(function (c) { for (var i = 0; i < c.p.length; i += 2) pts.push(U(c.p[i], c.p[i + 1])); });
        d.stops.forEach(function (s) { if (s.n || !d.sections.length) pts.push(U(s.x, s.y)); });
        var box = boxOf(pts, vw / vh, 1.22);
        new Sheet($('p-layer'), box, box.w / vw, 16, d, { here: p.here });
    }

    window.addEventListener('resize', function () { if (shown) plan(shown); if (open) drawBig(); showMini(); });
    return {
        init: function (words, c) { T = words; conf = c || {}; conf.Key = /^[a-z]$/i.test(conf.Key) ? conf.Key.toUpperCase() : 'J'; $('m-foot').innerHTML = '<kbd>' + conf.Key + '</kbd>' + esc(T.s_map); showMini(); },
        on: function () { return !!conf.Enabled; },
        key: function () { return conf.Key; },
        small: function () { return conf.Small !== false; },
        want: function (on) { wanted = on; showMini(); },
        data: function (d) { data = d || null; mini = null; now = { trains: [], taken: [], mine: [] }; if (open && data) { drawBig(); legend(); } showMini(); },
        trains: function (d) { now = d; if (big) { big.state(); legend(); } if (mini) mini.state(); },
        head: function (route, id, text) { next = id; if (open) { if ($('b-name')._t !== route) $('b-name').textContent = $('b-name')._t = route; if ($('b-next')._t !== text) $('b-next').innerHTML = $('b-next')._t = text; } if (big) big.next(); if (mini) mini.next(); },
        drive: function (d) { cab = !!d.inCab; if (d.pos) own = d.pos; if (cab) { slide(); ownBig(); } showMini(); },
        off: function () { data = own = mini = null; cab = false; setOpen(false); showMini(); },
        plan: plan, open: setOpen, place: function () { if (mini) place(); }
    };
};
