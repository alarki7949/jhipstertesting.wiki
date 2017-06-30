 //Create file path
            String dirpath = new ReWriterRunner().getPath()+"\\NewFiles";

            //Create directory if it doesn't exist
            File path = new File(dirpath);
            if (!path.exists()) {
                path.mkdir();
            }

            //Create file if it doesn't exist
            File yorc = new File(dirpath+"\\.yo-rc.json");
            if (!yorc.exists()) {
                yorc.createNewFile();
            }

            //Initialize filewriter
            FileWriter fw = new FileWriter(yorc);
            bw = new BufferedWriter(fw);

            //Print filled in mustache template
            mustache.execute(bw, new YorcReWriter()).flush();
            System.out.println("File written Successfully");