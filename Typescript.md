### Typescript Notes:

1. Installed from following npm    

     ` npm install -g typescript`

2. If you already installed typescript from Visual studio, we need to remove typescript path from Environment vairables.   

    - Go to environment PATH variables and remove typescript location   
    - Restart your machine

3. Typescript configuration documentation available   
   [https://github.com/Microsoft/TypeScript/wiki/tsconfig.json](https://github.com/Microsoft/TypeScript/wiki/tsconfig.json)
 
4. Visual Studio Code : If you are running typescript from CODE editor ...   
   - Keep args property empty in the tasks.json configuration file.
   - With no args, typescript compiler tsc will default take the tsconfig.json file as settings.   

  `{`    
	`"version": "0.1.0",	 `    
	`"command": "tsc",`     
	`"isShellCommand": true,`    
	`"showOutput": "silent",`    
         `"args": [], // keep this as empty arrray to consider tsconfig.json as default input`         
	`"problemMatcher": "$tsc"`    
  `}`

5. Typescript configuration file: tsconfig.json    
   - If you want run all the .ts files in the directory and sub directory, you need to remove the 'files' property from the tsconfig.json file.
   - All .ts files to --> .js file, you need to specify the output directory by --out property    
   - OUT property empty ( "out":"") will generate corresponding .js files from .ts.    
 
`{              `       
    `"compilerOptions": {       `	
        `"module": "commonjs",   `    		
        `"noImplicitAny": true,    `   		
        `"removeComments": true,   `    		
        `"preserveConstEnums": true, `    		
        `"out": "", // keep empty will generate files with respective.ts files  `    		
        `"sourceMap": true   `    		
    `}            `        
   `// ,"files": []  //remove this property for compile all *.ts files in directory/sub dir   `      
`}       `

5. NPM Grunt documentation [https://www.npmjs.com/package/grunt-ts](https://www.npmjs.com/package/grunt-ts)