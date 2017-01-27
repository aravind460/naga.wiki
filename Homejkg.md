cat output.log |egrep 'job_|running'| awk '{ print $6}'| uniq > nag.out

public static void main(String st[]) throws FileNotFoundException, InterruptedException{
        File file = new File("E:\\javahadooassign\\test.txt");
        @SuppressWarnings("resource")
        Scanner input = new Scanner(file);
        boolean keepReading = true;
        String line;
        try{
        while (keepReading) {
            line = input.nextLine();
            if(line.contains("%")){
                System.out.println(line);
                Thread.sleep(1000);
            }
            else if(line.contains("Retrieved")){
                System.out.println(line);
                System.exit(0);
            }
        
    } }catch(Exception e){
        System.exit(0);
    }
    }