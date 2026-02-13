public class SinkNodes {

    public static void main(String[] args) {

        int n = 5; // Number of nodes

        int[][] graph = new int[n][n];

        // A=0, B=1, C=2, D=3, E=4

        // A -> B, C, E
        graph[0][1] = 1;
        graph[0][2] = 1;
        graph[0][4] = 1;

        // B -> D
        graph[1][3] = 1;

        // C -> D, E
        graph[2][3] = 1;
        graph[2][4] = 1;

        int sinkCount = 0;

        for (int i = 0; i < n; i++) {
            boolean isSink = true;

            for (int j = 0; j < n; j++) {
                if (graph[i][j] == 1) {
                    isSink = false;
                    break;
                }
            }

            if (isSink) {
                sinkCount++;
            }
        }

        System.out.println(sinkCount);
    }
}
